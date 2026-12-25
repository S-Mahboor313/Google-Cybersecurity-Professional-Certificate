# Applying Filters to SQL Queries

## Scenario
As a security professional at a large organization, I investigated a potential security incident involving suspicious login attempts after business hours and supported targeted system updates across departments. I used SQL (MariaDB) to filter and retrieve relevant data from the `log_in_attempts` and `employees` tables.

## Tasks
* **After-Hours Login Investigation:** Used `WHERE` with `AND` to isolate failed login attempts occurring after business hours (`18:00`).
* **Date-Specific Filtering:** Applied the `OR` operator to retrieve all login attempts on the date of the suspicious activity (`2022-05-09`) and the day prior (`2022-05-08`).
* **Geolocation Exclusion:** Combined `NOT`, `LIKE`, and a wildcard (`%`) to filter out login attempts originating from Mexico (`MEX` and `MEXICO`).
* **Targeted Department Updates:** Used `AND`, `OR`, `NOT`, and `LIKE` operators on the `employees` table to identify specific groups (Marketing in the East building, Finance/Sales, and all non-IT departments) requiring security updates.
