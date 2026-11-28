# Low-Carbon Technology Trade: Relational Database (PostgreSQL)

Design and implementation of a **PostgreSQL** database built from two IMF datasets on trade in low-carbon technology products (1994–2023), then queried to answer one question:

> How were low-carbon technology export flows structured worldwide in 2021, and what strategic role did China play?

2021 was a record year for this trade, which made it a relevant case study.

> University project (BUT Science des Données, semester 2), by Ibrahim BENKHERFELLAH and Axel COULET.
> The report and the SQL comments are written in French.

## What's inside

- **Entity-relationship model**: `er_diagram/` (draw.io source and SVG export)
- **Relational schema and normal forms** (1NF to BCNF): `sql/normal_forms.sql`
- **Database creation and loading**: `sql/create_database.sql` (temporary staging tables, wide-to-long reshaping of the 30 yearly columns with `UNNEST`, normalized tables with primary and foreign keys)
- **Data reshaping in pandas** (wide to long format): `sql/reshape_data.ipynb`
- **Analysis queries** (joins, aggregates, filters) and a **Metabase dashboard**: `analysis/`
- **Full report**: `report.pdf`

![Metabase dashboard](analysis/dashboard.jpg)

## Data

Two datasets from the [IMF Climate Change Indicators Dashboard](https://climatedata.imf.org/):

- *Trade in Low Carbon Technology Products* (stored in `data/`)
- *Bilateral Trade in Low Carbon Technology Products* (about 80 MB, **not stored** in this repository: download it from the IMF dashboard and save it as `data/Bilateral_Trade_in_Low_Carbon_Technology_Products.csv`)

## Run it

From the repository root, with PostgreSQL installed:

```bash
psql -d <your_database> -f sql/create_database.sql
```

The `\copy` commands read the CSV files from `data/`, relative to the folder where `psql` is started.

## License

All rights reserved: you can read this work, but copying or reusing it requires permission. See [LICENSE](LICENSE).
