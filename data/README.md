# Housing practice data

The original housing dataset was excluded because its provenance, redistribution rights, and privacy suitability are unverified. The repository supplies no housing dataset or replacement download. The housing notebooks retain their plotting exercises and require a separately obtained, cleared local CSV to run them.

Use a source you have permission to use for this purpose and that represents no identifiable people or properties. An independently generated synthetic fixture is also suitable if clearly labeled. Keep the CSV outside the project tree and point the notebooks to it before launching Jupyter.

```sh
export HOUSING_PRACTICE_CSV=/path/to/cleared-housing-practice.csv
```

| Required column | Meaning |
|---|---|
| `district` | Coarse grouping label suitable for public charts |
| `rooms` | Room count |
| `size` | Floor area in square metres |
| `price` | Numeric price in one consistent, documented currency |

The exercises load only these four columns, and some apply cutoffs to area, rooms or price. Record the source, units and reuse terms for any analysis you share. Avoid direct identifiers and combinations of fields that could identify individual properties. Clear notebook outputs before sharing work based on any restricted input.
