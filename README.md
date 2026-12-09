# Data-Masking

# Data Masking in Databricks

## 1. Overview

Data masking is a data-protection technique that hides, replaces, or
transforms sensitive values so that users can work with data without
seeing the original information.

In Databricks, masking can be implemented using **Unity Catalog**,
**dynamic views**, **column masks**, **row filters**, SQL functions, and
controlled access to tables and views.

Typical sensitive fields include:

-   Personally identifiable information (PII): name, email address,
    phone number, postal address
-   Financial information: bank account number, card number, salary
-   Government identifiers: tax IDs, passport numbers, national
    identifiers
-   Health or other confidential business information

> Important: Masking is not a replacement for access control,
> encryption, auditing, or secure data handling. Choose the control that
> matches the threat model and regulatory requirements.

## 2. Why data masking is required

-   Protect confidential and regulated information.
-   Allow analysts and developers to use realistic data without exposing
    raw identifiers.
-   Apply least-privilege access to sensitive columns.
-   Support development, testing, reporting, and data-sharing use cases.
-   Reduce the risk of accidental disclosure.

## 3. Common masking approaches

  -----------------------------------------------------------------------
  Approach                Description             Typical use
  ----------------------- ----------------------- -----------------------
  Static masking          Creates a separately    Non-production datasets
                          masked copy of the data 

  Dynamic masking         Masks values when a     Shared production
                          user queries the data   tables

  Partial masking         Reveals only selected   Phone or account
                          characters              numbers

  Null masking            Returns `NULL` for      Highly restricted
                          unauthorized users      fields

  Tokenization            Replaces sensitive      Reversible business
                          values with tokens,     workflows
                          with a separately       
                          protected mapping       

  Hashing                 Produces a one-way      Matching or
                          digest                  deduplication when
                                                  designed carefully
  -----------------------------------------------------------------------

Hashing is not automatically anonymization. Low-entropy values such as
phone numbers can sometimes be guessed using dictionary attacks. Use a
keyed HMAC or a properly designed tokenization service when appropriate.

## 4. Unity Catalog security prerequisites

For centrally governed masking, use Unity Catalog and:

1.  Store governed data in Unity Catalog tables.
2.  Grant users or groups only the permissions they need.
3.  Use groups for role-based access rather than granting access user by
    user.
4.  Define masking policies and apply them to sensitive columns.
5.  Test behavior using identities from each access group.
6.  Audit grants and policy changes.

The exact syntax and feature availability can vary by Databricks
Runtime, SQL warehouse, and workspace configuration. Confirm support in
your Databricks environment before deploying.

## 5. Example data

The following example creates a table containing sensitive customer
information.

``` sql
CREATE SCHEMA IF NOT EXISTS main.customer;

CREATE TABLE IF NOT EXISTS main.customer.customer_pii (
    customer_id BIGINT,
    customer_name STRING,
    email STRING,
    phone STRING,
    account_number STRING,
    country STRING
)
USING DELTA;

INSERT INTO main.customer.customer_pii VALUES
(101, 'Anita Rao', 'anita@example.com', '9876543210', '123456789012', 'India'),
(102, 'Rahul Shah', 'rahul@example.com', '9123456780', '987654321098', 'India');
```

Use synthetic values in demonstrations and tests. Do not place real
customer information in sample scripts or notebooks.

## 6. Dynamic masking with a view

A simple way to implement query-time masking is to expose a view that
returns masked values.

``` sql
CREATE OR REPLACE VIEW main.customer.customer_masked AS
SELECT
    customer_id,
    customer_name,
    CASE
        WHEN is_account_group_member('pii_readers')
            THEN email
        ELSE concat('****', substring(email, instr(email, '@')))
    END AS email,
    CASE
        WHEN is_account_group_member('pii_readers')
            THEN phone
        ELSE concat('******', right(phone, 4))
    END AS phone,
    CASE
        WHEN is_account_group_member('pii_readers')
            THEN account_number
        ELSE concat('********', right(account_number, 4))
    END AS account_number,
    country
FROM main.customer.customer_pii;
```

`is_account_group_member()` checks membership in a Databricks
account-level group. Use the group name and identity model configured in
your environment. If your workspace uses a different supported identity
function or group setup, adapt the expression accordingly.

Grant consumers access to the view, not the underlying table:

``` sql
GRANT SELECT ON VIEW main.customer.customer_masked TO `customer_analysts`;

-- Do not grant the analyst group direct SELECT access to customer_pii.
```

The group that is permitted to see raw values must be managed carefully.
Also validate whether the view owner and consumers have the intended
underlying privileges under your Unity Catalog configuration.

## 7. Column masks in Unity Catalog

Unity Catalog supports column-level masking policies on supported
configurations. A column mask is a function that determines the value
returned for a column based on the querying identity or other policy
logic.

A simplified SQL function example:

``` sql
CREATE OR REPLACE FUNCTION main.customer.mask_email(email STRING)
RETURNS STRING
RETURN
  CASE
    WHEN is_account_group_member('pii_readers') THEN email
    ELSE concat('****', substring(email, instr(email, '@')))
  END;
```

Apply the function as a column mask where supported:

``` sql
ALTER TABLE main.customer.customer_pii
ALTER COLUMN email
SET MASK main.customer.mask_email;
```

Repeat with suitable masking functions for other sensitive columns.
Before using this in production, verify the current Unity Catalog
column-mask syntax, supported data types, privileges, and
runtime/warehouse requirements in the official Databricks documentation.

## 8. Static masking for non-production data

Static masking creates a new dataset with transformed values. This is
useful when developers or testers should never receive the original
values.

``` sql
CREATE OR REPLACE TABLE main.customer.customer_pii_test AS
SELECT
    customer_id,
    concat('Customer_', CAST(customer_id AS STRING)) AS customer_name,
    concat('user', CAST(customer_id AS STRING), '@example.test') AS email,
    concat('000000', right(phone, 4)) AS phone,
    concat('XXXXXXXX', right(account_number, 4)) AS account_number,
    country
FROM main.customer.customer_pii;
```

This is an illustrative transformation, not a universal anonymization
method. If values must remain consistent across tables, generate
deterministic replacements using a controlled tokenization or keyed
hashing approach. Protect the source table and any mapping data
separately.

## 9. Row-level filtering versus column masking

These controls solve different problems:

-   **Column masking** changes what value a user sees in a column.
-   **Row filtering** controls which records a user can see.
-   **Table permissions** control whether a user can access the table or
    view at all.

For example, a regional analyst might be allowed to see only records for
their assigned region, while phone and email values remain masked.
Implement row filters using the supported Unity Catalog row-filter
functionality or governed views, and test the combined behavior with
masking.

## 10. Recommended architecture

``` text
Source systems
      |
      v
Bronze Delta tables
(Raw data - restricted access)
      |
      v
Silver Delta tables
(Cleansed and classified data)
      |
      +------------------------------+
      |                              |
      v                              v
Sensitive governed tables       Non-sensitive tables
(Unity Catalog)                  (Unity Catalog)
      |
      v
Column masks / row filters / governed views
      |
      +------------------------------+
      |                              |
      v                              v
Authorized PII users             Analysts / developers
Raw values where permitted       Masked values and permitted rows
```

Keep raw Bronze data highly restricted. Apply classification and
governance as data moves through the platform. Do not assume that a
downstream view protects data if users can still query the raw table
directly.

## 11. Best practices

1.  **Classify data:** Identify PII, financial, confidential, and
    regulated fields.
2.  **Use least privilege:** Restrict direct access to raw tables.
3.  **Prefer centralized policies:** Use Unity Catalog policies where
    supported rather than duplicating masking logic across notebooks.
4.  **Use groups:** Manage access through identity groups and controlled
    membership.
5.  **Separate environments:** Use masked or synthetic datasets in
    development and testing.
6.  **Protect token maps and keys:** Store secrets in an approved
    secret-management system and tightly restrict access.
7.  **Avoid weak masking:** Replacing only a few characters may not be
    sufficient for sensitive identifiers.
8.  **Test inference risks:** Check whether combinations of fields can
    reveal a person's identity.
9.  **Audit access:** Monitor grants, policy changes, and queries
    against sensitive data.
10. **Review exports:** Masking in a table or view does not
    automatically protect screenshots, downloads, extracts, or copies
    made elsewhere.
11. **Document ownership:** Assign data owners and policy approvers.
12. **Re-test after changes:** Validate permissions and masking after
    schema, group, or platform changes.

## 12. Validation and testing checklist

-   [ ] An unauthorized user sees masked values.
-   [ ] An authorized PII user sees raw values only where approved.
-   [ ] Analysts cannot bypass the policy by querying the base table.
-   [ ] Users cannot access restricted columns through another view or
    table.
-   [ ] Row filters and column masks work together as intended.
-   [ ] Development and test environments do not contain unmasked
    production PII.
-   [ ] Group membership changes take effect as expected.
-   [ ] Audit logs and monitoring capture relevant access.
-   [ ] Data exports and downstream integrations have separate controls.
-   [ ] Policy behavior is tested after deployment.

## 13. Interview explanation

**Question: How do you implement data masking in Azure Databricks?**

**Answer:**

I classify sensitive columns such as email, phone number, bank account
number, and other PII. I store governed data in Unity Catalog and apply
least-privilege permissions through identity groups. For query-time
protection, I use Unity Catalog column masks or governed views with
conditional logic so authorized users can see original values while
other users see masked values. For development and testing, I create
statically masked or synthetic datasets. I also use row-level filters
when access must be restricted by region, department, or tenant.
Finally, I validate access with different user groups and monitor access
through audit and governance controls.

## 14. Further reading

-   [Databricks documentation: Unity
    Catalog](https://docs.databricks.com/en/data-governance/unity-catalog/index.html)
-   [Databricks documentation: Column
    masks](https://docs.databricks.com/en/tables/row-and-column-filters.html)
-   [Databricks documentation: Row filters and column
    masks](https://docs.databricks.com/en/tables/row-and-column-filters.html)
-   [Databricks documentation: SQL language
    reference](https://docs.databricks.com/en/sql/language-manual/index.html)

> Documentation and feature support change over time. Check the current
> Databricks documentation and your workspace's feature availability
> before applying policies in production.
