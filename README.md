# SQL Study

[Português](README.pt-BR.md)

Hands-on study of raw SQL in PostgreSQL: JOINs, GROUP BY, HAVING and subqueries. I use the real schema of my system in production, [Nippon Detail & Custom](https://nippon-detail.netlify.app), as a complement to the SQLAlchemy I use every day.

## Context

I work with FastAPI + SQLAlchemy, where the ORM hides most of the SQL. This repository is where I practice writing queries by hand, without the ORM, to really understand what happens underneath and be able to explain it in technical interviews.

## Schema

```sql
client   (client_id, name, cpf, expired)
vehicle  (vehicle_id, client_id, model, plate, active)
service  (service_id, vehicle_id, client_id, title, value, finish, date_release)
material (material_id, name, quantity, value, total_value)
expense  (expense_id, name, value, date, origin)
```

## Content

The comments in the files are in Portuguese.

- [01 - SELECT and WHERE](./01-select-where.sql)
- [02 - JOINs (INNER and LEFT)](./02-joins.sql)
- [03 - GROUP BY and HAVING](./03-group-by-having.sql)
- [04 - Subqueries](./04-subqueries.sql)
- [05 - Mixed exercises](./05-exercicios-mistos.sql)
- [06 - Mixed exercises 2](./06-exercicios-mistos-2.sql)

## Concepts covered

- `SELECT` / `WHERE` (filters with `AND`, `OR`, `BETWEEN`, `LIKE`)
- `INNER JOIN` vs `LEFT JOIN` (including a triple JOIN)
- `GROUP BY` with aggregate functions (`COUNT`, `SUM`, `AVG`, `MAX`, `MIN`)
- `HAVING` (filter after aggregation)
- `ORDER BY` and `LIMIT`
- `DATE_TRUNC` (grouping by period)
- Subqueries: scalar, with `IN` / `NOT IN`, and correlated (`EXISTS` / `NOT EXISTS`)

## Next steps

- Subquery in `FROM` (derived table), needed for cases like "average of the totals grouped by client"
- Window functions (`ROW_NUMBER`, `RANK`, `OVER PARTITION BY`)
- CTEs (`WITH ... AS`)
