# PounceApps sample databases

Free, ready-to-query **SQLite** databases for learning and practicing SQL. Each is a single `.db` file — open it in [PounceSQL](https://pouncesql.com) (one click in **Settings → Learn SQL**), or in any SQLite tool (`sqlite3`, DB Browser, DBeaverLite, etc.).

Made to help people learn SQL. Free to use, share, and remix. Contributions welcome — see [Contributing](#contributing).

## Databases

| File | Rows | Great for | Try |
|------|------|-----------|-----|
| [`starwars.db`](starwars.db) | 61 planets · 87 characters | **JOINs**, foreign keys | `SELECT p.name FROM people p JOIN planet pl ON p.planet_id=pl.id WHERE pl.name='Tatooine';` |
| [`pokemon.db`](pokemon.db) | 800 Pokémon | `SELECT` · `WHERE` · aggregates | `SELECT name, attack FROM pokemon WHERE type1='Fire' ORDER BY attack DESC LIMIT 10;` |
| [`chinook.db`](chinook.db) | 11 tables · 3,500 tracks | complex joins, subqueries | `SELECT BillingCountry, SUM(Total) FROM Invoice GROUP BY 1 ORDER BY 2 DESC;` |
| [`countries.db`](countries.db) | 250 countries | `GROUP BY`, aggregates | `SELECT region, SUM(population) FROM countries GROUP BY region ORDER BY 2 DESC;` |
| [`olympics.db`](olympics.db) | 11,084 medal tallies | joins, aggregates, **trend charts** | `SELECT year, SUM(medals) FROM medal_counts WHERE noc='USA' AND medal='Gold' GROUP BY year;` |
| [`comics.db`](comics.db) | 23,272 characters | filters, Marvel vs DC | `SELECT publisher, COUNT(*) FROM characters WHERE align='Bad' GROUP BY publisher;` |
| [`olympics-detailed.db`](olympics-detailed.db) | 39,783 individual medals | every medal with athlete, event & age (larger — 4.7 MB) | `SELECT athlete, COUNT(*) c FROM medals WHERE medal='Gold' GROUP BY athlete ORDER BY c DESC LIMIT 10;` |

## Credits & licenses

Every dataset keeps the license of its original source. Please credit the sources if you reuse the data.

- **Star Wars** — from [alexisrolland/star-wars-data](https://github.com/alexisrolland/star-wars-data) (built on [SWAPI](https://swapi.dev)). Inspired by [Cockroach Labs](https://www.cockroachlabs.com/blog/star-wars-sql/) and the [`starwarsdb`](https://cran.r-project.org/web/packages/starwarsdb/) R package.
- **Pokémon** — the classic Kaggle Pokémon dataset. Learning ideas from [TempeHS](https://github.com/TempeHS/Learn_SQL_Basics), [Yi Zheng](https://yi-zheng1709.medium.com/sql-basics-lets-play-with-pok%C3%A9mon-data-d81709c9d7ae), and [lucvalsal](https://github.com/lucvalsal/pokemon-database).
- **Chinook (music store)** — the [Chinook](https://github.com/lerocha/chinook-database) sample database. MIT licensed.
- **World countries** — country facts from [mledoze/countries](https://github.com/mledoze/countries) (MIT); population & GDP from the [World Bank](https://data.worldbank.org) (CC BY 4.0).
- **Olympic medals / athletes** — the ["120 years of Olympic history"](https://github.com/rgriff23/Olympic_history) dataset, originally compiled from [Sports Reference](https://www.sports-reference.com).
- **Marvel & DC characters** — FiveThirtyEight's [comic-characters](https://github.com/fivethirtyeight/data/tree/master/comic-characters) data (CC BY 4.0), sourced from the Marvel and DC wikis.

PounceApps is not affiliated with or endorsed by any of these franchises or organizations. These databases are provided for **educational use**.

## Using with PounceSQL

The bundled databases (Star Wars, Pokémon, Music store, World countries) install offline with one click. The rest download from this repo on first load. Everything lives in `~/Documents/pouncesql/learn` and can be removed or reloaded any time.

Don't have PounceSQL? It's a free, native macOS SQL client — [pouncesql.com](https://pouncesql.com).

## Contributing

Have an idea, a question about learning SQL, or a dataset to suggest? Start a thread in [**Discussions**](https://github.com/pounceapps/sample-databases/discussions) — it's the home for sample data & learning.

Got a fun, cleanly-licensed dataset that teaches something? **Pull requests welcome.**

1. Add a small SQLite `.db` (aim for < 5 MB; keep tables tidy and column names clear).
2. Add a row to the table above with a sample query, and a credit line with the source + license.
3. Open a PR. All PRs are reviewed before merging.

Please only submit data you have the right to redistribute, and always credit the source.

## License

The packaging and documentation in this repo are released under CC0 (public domain). **Individual datasets retain their original licenses** — see Credits above.
