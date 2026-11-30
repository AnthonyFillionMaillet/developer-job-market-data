# Developer job market data

Live developer job postings by technology and by country: number of postings, companies hiring, remote share and published salaries. Aggregates only, never an individual posting.

Figures as of 2026-11-30. A new release every week.

The same numbers, page by page: https://sharpskill.dev/en/jobs

## Postings that state a salary, by country

Share of postings that state a salary, among those employers publish on their own career site, freelance excluded, for countries with at least 30 such postings. Same scope for every country.

| Country | Postings in scope | State a salary |
| --- | ---: | ---: |
| United States | 1,525 | 35 % |
| Canada | 151 | 21 % |
| United Kingdom | 233 | 17 % |
| Netherlands | 66 | 9 % |
| Ireland | 53 | 8 % |
| Germany | 136 | 7 % |
| Spain | 73 | 7 % |
| Portugal | 71 | 4 % |
| France | 483 | 3 % |
| Brazil | 147 | 2 % |
| Israel | 53 | 2 % |
| India | 378 | 1 % |
| Romania | 83 | 1 % |
| China | 67 | 0 % |
| Singapore | 59 | 0 % |

File: [data/pay_transparency.csv](data/pay_transparency.csv)

## By technology

| Technology | Live postings | Companies | Remote | Median salary (EUR per year) |
| --- | ---: | ---: | ---: | ---: |
| [DevOps](https://sharpskill.dev/en/jobs/devops) | 4,549 | 1,822 | 55 % | 123,000 |
| [Data Science & ML](https://sharpskill.dev/en/jobs/data-science) | 3,557 | 1,292 | 45 % | 159,000 |
| [Data Engineering](https://sharpskill.dev/en/jobs/data-engineering) | 2,162 | 1,034 | 50 % | 120,000 |
| [Data Analytics](https://sharpskill.dev/en/jobs/data-analytics) | 1,700 | 982 | 62 % | 106,000 |
| [.NET](https://sharpskill.dev/en/jobs/dotnet) | 816 | 455 | 57 % | 89,000 |
| [Spring Boot](https://sharpskill.dev/en/jobs/spring-boot) | 753 | 376 | 46 % | 90,000 |
| [React / Next.js](https://sharpskill.dev/en/jobs/react-next) | 489 | 310 | 63 % | 96,000 |
| [Django](https://sharpskill.dev/en/jobs/django) | 370 | 229 | 53 % | 88,000 |
| [Android](https://sharpskill.dev/en/jobs/android) | 342 | 148 | 57 % | 113,000 |
| [Node.js / NestJS](https://sharpskill.dev/en/jobs/node-nestjs) | 294 | 197 | 67 % | 81,000 |
| [iOS](https://sharpskill.dev/en/jobs/ios) | 288 | 112 | 37 % | 108,000 |
| [Go](https://sharpskill.dev/en/jobs/go) | 216 | 124 | 62 % | 114,000 |
| [Angular](https://sharpskill.dev/en/jobs/angular) | 184 | 104 | 30 % | 84,000 |
| [Ruby on Rails](https://sharpskill.dev/en/jobs/ruby-on-rails) | 108 | 73 | 72 % | 130,000 |
| [React Native](https://sharpskill.dev/en/jobs/react-native) | 101 | 67 | 72 % | 85,000 |
| [Vue.js / Nuxt.js](https://sharpskill.dev/en/jobs/vue-nuxt) | 85 | 63 | 42 % | 87,000 |
| [Rust](https://sharpskill.dev/en/jobs/rust) | 80 | 46 | 54 % | 126,000 |
| [Laravel](https://sharpskill.dev/en/jobs/laravel) | 76 | 50 | 70 % | 67,000 |
| [Symfony](https://sharpskill.dev/en/jobs/symfony) | 63 | 42 | 40 % | 57,000 |
| [Flutter](https://sharpskill.dev/en/jobs/flutter) | 46 | 30 | 63 % |  |

File: [data/technologies.csv](data/technologies.csv)

## Files

`data/` holds the latest release. `history/` stacks every release in the same columns, so each file there is a time series. `data/dataset.json` is the latest release in one file.

| File | One row per | Rows |
| --- | --- | --- |
| [data/overview.csv](data/overview.csv) | release | 1 |
| [data/technologies.csv](data/technologies.csv) | technology | 20 |
| [data/technologies_by_country.csv](data/technologies_by_country.csv) | technology and country | 521 |
| [data/countries.csv](data/countries.csv) | country | 36 |
| [data/seniority.csv](data/seniority.csv) | seniority level, for a technology, a technology in a country, or a country | 1044 |
| [data/cities.csv](data/cities.csv) | city, for a technology or for a country | 606 |
| [data/pay_transparency.csv](data/pay_transparency.csv) | country | 15 |

### overview.csv

All technologies and countries together.

- `date`: Day of the figures (UTC).
- `open_jobs`: Live postings.
- `companies`: Companies with at least one live posting.
- `countries`: Countries with at least one live posting.
- `remote_pct`: Share of remote postings, percent.
- `with_salary_pct`: Share of postings that state a salary, percent.
- `salary_median_eur`: Median published salary, euros per year, rounded to 1,000. Empty under 8 postings with a salary.

### technologies.csv

Worldwide figures of each technology.

- `date`: Day of the figures (UTC).
- `technology`: Technology identifier, as in the page address.
- `technology_name`: Technology name.
- `open_jobs`: Live postings.
- `companies`: Companies with at least one live posting.
- `countries`: Countries with at least one live posting.
- `new_jobs_7d`: Postings that appeared in the last 7 days. Empty when not published.
- `remote_pct`: Share of remote postings, percent.
- `with_salary_pct`: Share of postings that state a salary, percent.
- `freelance_pct`: Share of freelance contracts, percent.
- `salary_median_eur`: Median published salary, euros per year, rounded to 1,000. Empty under 8 postings with a salary.
- `day_rate_median_eur`: Median published freelance day rate, euros per day, rounded to 5. Empty under 8 postings with a rate.
- `url`: Page of the technology.

### technologies_by_country.csv

Each technology in each country where it is published. The detail columns are filled when the pair has its own page.

- `date`: Day of the figures (UTC).
- `technology`: Technology identifier, as in the page address.
- `technology_name`: Technology name.
- `country_code`: ISO 3166-1 alpha-2 country code.
- `country`: Country name in English.
- `open_jobs`: Live postings.
- `salary_median_eur`: Median published salary, euros per year, rounded to 1,000. Empty under 8 postings with a salary.
- `salary_p25_eur`: Lower quartile of published salaries, euros per year, rounded to 1,000.
- `salary_p75_eur`: Upper quartile of published salaries, euros per year, rounded to 1,000.
- `has_page`: true when the pair has its own page; the columns to the right are filled only then.
- `companies`: Companies with at least one live posting.
- `new_jobs_7d`: Postings that appeared in the last 7 days. Empty when not published.
- `remote_pct`: Share of remote postings, percent.
- `with_salary_pct`: Share of postings that state a salary, percent.
- `day_rate_median_eur`: Median published freelance day rate, euros per day, rounded to 5.
- `currency`: Currency of the country.
- `salary_median_local`: Median published salary in the currency of the country, per year, rounded.
- `url`: Page of the pair.

### countries.csv

All technologies together in each country that has its own page.

- `date`: Day of the figures (UTC).
- `country_code`: ISO 3166-1 alpha-2 country code.
- `country`: Country name in English.
- `open_jobs`: Live postings.
- `companies`: Companies with at least one live posting.
- `new_jobs_7d`: Postings that appeared in the last 7 days. Empty when not published.
- `remote_pct`: Share of remote postings, percent.
- `with_salary_pct`: Share of postings that state a salary, percent.
- `salary_median_eur`: Median published salary, euros per year, rounded to 1,000. Empty under 8 postings with a salary.
- `currency`: Currency of the country.
- `salary_median_local`: Median published salary in the currency of the country, per year, rounded.
- `url`: Page of the country.

### seniority.csv

Postings and published salaries by seniority level. An empty technology means all technologies of the country; an empty country means worldwide.

- `date`: Day of the figures (UTC).
- `technology`: Technology identifier, as in the page address.
- `technology_name`: Technology name.
- `country_code`: ISO 3166-1 alpha-2 country code.
- `country`: Country name in English.
- `level`: Seniority level.
- `open_jobs`: Live postings of that level.
- `salary_median_eur`: Median published salary, euros per year, rounded to 1,000. Empty under 8 postings with a salary.
- `salary_p25_eur`: Lower quartile of published salaries, euros per year, rounded to 1,000.
- `salary_p75_eur`: Upper quartile of published salaries, euros per year, rounded to 1,000.

### cities.csv

Cities with the most live postings. An empty technology means all technologies of the country.

- `date`: Day of the figures (UTC).
- `technology`: Technology identifier, as in the page address.
- `technology_name`: Technology name.
- `country_code`: ISO 3166-1 alpha-2 country code.
- `country`: Country name in English.
- `city`: City.
- `open_jobs`: Live postings in the city.

### pay_transparency.csv

Share of postings that state a salary, among those employers publish on their own career site, freelance excluded, for countries with at least 30 such postings. Same scope for every country.

- `date`: Day of the figures (UTC).
- `country_code`: ISO 3166-1 alpha-2 country code.
- `country`: Country name in English.
- `career_site_postings`: Postings in that scope.
- `with_salary_pct`: Share of them that state a salary, percent.

## Method

- Salaries as published by employers in their postings, estimates excluded, converted to euros per year at the rate of the day.
- Median and lower-to-upper-quartile range over the postings that show a salary. A median appears from 8 postings.
- Amounts are rounded as on the pages: to 1,000 euros per year and to 5 euros per day.
- An empty cell means the figure is not published, most often because there are too few postings behind it.

## Reuse

Free to quote and republish, with a link to the source page ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).

Suggested credit: Source: SharpSkill, developer job market, 2026-11-30. https://sharpskill.dev/en/jobs

## Pages

Technologies: [DevOps](https://sharpskill.dev/en/jobs/devops) · [Data Science & ML](https://sharpskill.dev/en/jobs/data-science) · [Data Engineering](https://sharpskill.dev/en/jobs/data-engineering) · [Data Analytics](https://sharpskill.dev/en/jobs/data-analytics) · [.NET](https://sharpskill.dev/en/jobs/dotnet) · [Spring Boot](https://sharpskill.dev/en/jobs/spring-boot) · [React / Next.js](https://sharpskill.dev/en/jobs/react-next) · [Django](https://sharpskill.dev/en/jobs/django) · [Android](https://sharpskill.dev/en/jobs/android) · [Node.js / NestJS](https://sharpskill.dev/en/jobs/node-nestjs) · [iOS](https://sharpskill.dev/en/jobs/ios) · [Go](https://sharpskill.dev/en/jobs/go) · [Angular](https://sharpskill.dev/en/jobs/angular) · [Ruby on Rails](https://sharpskill.dev/en/jobs/ruby-on-rails) · [React Native](https://sharpskill.dev/en/jobs/react-native) · [Vue.js / Nuxt.js](https://sharpskill.dev/en/jobs/vue-nuxt) · [Rust](https://sharpskill.dev/en/jobs/rust) · [Laravel](https://sharpskill.dev/en/jobs/laravel) · [Symfony](https://sharpskill.dev/en/jobs/symfony) · [Flutter](https://sharpskill.dev/en/jobs/flutter)

Countries: [United States](https://sharpskill.dev/en/jobs/country/us) · [France](https://sharpskill.dev/en/jobs/country/fr) · [Ukraine](https://sharpskill.dev/en/jobs/country/ua) · [United Kingdom](https://sharpskill.dev/en/jobs/country/gb) · [Germany](https://sharpskill.dev/en/jobs/country/de) · [India](https://sharpskill.dev/en/jobs/country/in) · [Canada](https://sharpskill.dev/en/jobs/country/ca) · [Brazil](https://sharpskill.dev/en/jobs/country/br) · [Netherlands](https://sharpskill.dev/en/jobs/country/nl) · [Spain](https://sharpskill.dev/en/jobs/country/es) · [Switzerland](https://sharpskill.dev/en/jobs/country/ch) · [Poland](https://sharpskill.dev/en/jobs/country/pl) · [Mexico](https://sharpskill.dev/en/jobs/country/mx) · [Portugal](https://sharpskill.dev/en/jobs/country/pt) · [Romania](https://sharpskill.dev/en/jobs/country/ro) · [Philippines](https://sharpskill.dev/en/jobs/country/ph) · [Chile](https://sharpskill.dev/en/jobs/country/cl) · [Argentina](https://sharpskill.dev/en/jobs/country/ar) · [Singapore](https://sharpskill.dev/en/jobs/country/sg) · [Colombia](https://sharpskill.dev/en/jobs/country/co) · [Ireland](https://sharpskill.dev/en/jobs/country/ie) · [China](https://sharpskill.dev/en/jobs/country/cn) · [South Africa](https://sharpskill.dev/en/jobs/country/za) · [Israel](https://sharpskill.dev/en/jobs/country/il) · [Australia](https://sharpskill.dev/en/jobs/country/au) · [Vietnam](https://sharpskill.dev/en/jobs/country/vn) · [Belgium](https://sharpskill.dev/en/jobs/country/be) · [Bulgaria](https://sharpskill.dev/en/jobs/country/bg) · [Japan](https://sharpskill.dev/en/jobs/country/jp) · [Sweden](https://sharpskill.dev/en/jobs/country/se) · [Italy](https://sharpskill.dev/en/jobs/country/it) · [Pakistan](https://sharpskill.dev/en/jobs/country/pk) · [Morocco](https://sharpskill.dev/en/jobs/country/ma) · [Greece](https://sharpskill.dev/en/jobs/country/gr) · [Serbia](https://sharpskill.dev/en/jobs/country/rs) · [Czechia](https://sharpskill.dev/en/jobs/country/cz)
