# Day-58-100-Days-challenge-in-cybersecurity-
## Day 58: SQL Views & Data Security 🛡️

### Overview
Explored the role of **SQL Views** as a mechanism for data control and abstraction. In a production environment, exposing raw tables is a significant security risk. Views provide a "Virtual Table" layer that enforces security policies at the database level.

### Key Concepts
* **Virtual Tables:** Views do not store data; they dynamically pull from base tables, allowing for real-time data masking.
* **Complexity Abstraction:** Simplified multi-table JOINs into single-object queries to minimize human error during audits.
* **DML Restrictions:** Learned how `INSERT`, `UPDATE`, and `DELETE` behave differently across Simple vs. Complex views.
* **Hardening:** Using `WITH READ ONLY` to prevent unauthorized data modification through the application layer.

### The Security Perspective (PoLP)
Applied the **Principle of Least Privilege** by creating a restricted view for a hypothetical "Support Role":
```sql
-- Masking sensitive credit card data while providing necessary info
CREATE VIEW vw_support_access AS
SELECT user_id, email, RIGHT(credit_card, 4) as card_suffix
FROM sensitive_user_data;
