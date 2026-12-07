# Developer job market data

Live developer job postings by technology and by country: number of postings, companies hiring, remote share and published salaries. Aggregates only, never an individual posting.

Figures as of 2026-12-07. A new release every week.

The same numbers, page by page: https://sharpskill.dev/en/jobs

## Postings that state a salary, by country

Share of postings that state a salary, among those employers publish on their own career site, freelance excluded, for countries with at least 30 such postings. Same scope for every country.

| Country | Postings in scope | State a salary |
| --- | ---: | ---: |
| United States | 1,450 | 34 % |
| United Kingdom | 244 | 16 % |
| Canada | 148 | 16 % |
| Spain | 84 | 8 % |
| Portugal | 73 | 8 % |
| Netherlands | 59 | 8 % |
| Switzerland | 55 | 7 % |
| Israel | 54 | 7 % |
| Germany | 154 | 5 % |
| France | 456 | 4 % |
| Brazil | 137 | 2 % |
| Romania | 96 | 2 % |
| China | 64 | 2 % |
| India | 374 | 1 % |
| Singapore | 59 | 0 % |

File: [data/pay_transparency.csv](data/pay_transparency.csv)

## By technology

| Technology | Live postings | Companies | Remote | Median salary (EUR per year) |
| --- | ---: | ---: | ---: | ---: |
| [DevOps](https://sharpskill.dev/en/jobs/devops) | 4,615 | 1,842 | 56 % | 120,000 |
| [Data Science & ML](https://sharpskill.dev/en/jobs/data-science) | 2,729 | 1,000 | 44 % | 169,000 |
| [Data Engineering](https://sharpskill.dev/en/jobs/data-engineering) | 2,133 | 1,016 | 51 % | 120,000 |
| [Data Analytics](https://sharpskill.dev/en/jobs/data-analytics) | 1,687 | 989 | 62 % | 102,000 |
| [AI Engineering](https://sharpskill.dev/en/jobs/ai-engineering) | 1,086 | 542 | 50 % | 147,000 |
| [.NET](https://sharpskill.dev/en/jobs/dotnet) | 837 | 489 | 57 % | 90,000 |
| [Spring Boot](https://sharpskill.dev/en/jobs/spring-boot) | 748 | 391 | 47 % | 92,000 |
| [React / Next.js](https://sharpskill.dev/en/jobs/react-next) | 492 | 322 | 64 % | 96,000 |
| [Android](https://sharpskill.dev/en/jobs/android) | 390 | 142 | 65 % | 85,000 |
| [Django](https://sharpskill.dev/en/jobs/django) | 365 | 230 | 54 % | 89,000 |
| [iOS](https://sharpskill.dev/en/jobs/ios) | 304 | 122 | 41 % | 104,000 |
| [Node.js / NestJS](https://sharpskill.dev/en/jobs/node-nestjs) | 257 | 173 | 67 % | 82,000 |
| [Go](https://sharpskill.dev/en/jobs/go) | 209 | 120 | 65 % | 104,000 |
| [Angular](https://sharpskill.dev/en/jobs/angular) | 186 | 119 | 32 % | 87,000 |
| [Ruby on Rails](https://sharpskill.dev/en/jobs/ruby-on-rails) | 121 | 68 | 74 % | 146,000 |
| [Laravel](https://sharpskill.dev/en/jobs/laravel) | 113 | 51 | 79 % | 67,000 |
| [React Native](https://sharpskill.dev/en/jobs/react-native) | 100 | 68 | 74 % | 91,000 |
| [Rust](https://sharpskill.dev/en/jobs/rust) | 88 | 56 | 59 % | 126,000 |
| [Vue.js / Nuxt.js](https://sharpskill.dev/en/jobs/vue-nuxt) | 87 | 57 | 55 % | 87,000 |
| [Symfony](https://sharpskill.dev/en/jobs/symfony) | 81 | 55 | 37 % | 78,000 |
| [Flutter](https://sharpskill.dev/en/jobs/flutter) | 42 | 28 | 60 % |  |

File: [data/technologies.csv](data/technologies.csv)

## Files

`data/` holds the latest release. `history/` stacks every release in the same columns, so each file there is a time series. `data/dataset.json` is the latest release in one file.

| File | One row per | Rows |
| --- | --- | --- |
| [data/overview.csv](data/overview.csv) | release | 1 |
| [data/technologies.csv](data/technologies.csv) | technology | 21 |
| [data/technologies_by_country.csv](data/technologies_by_country.csv) | technology and country | 586 |
| [data/countries.csv](data/countries.csv) | country | 36 |
| [data/seniority.csv](data/seniority.csv) | seniority level, for a technology, a technology in a country, or a country | 1083 |
| [data/cities.csv](data/cities.csv) | city, for a technology or for a country | 613 |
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

## Changes

- 2026-12-04: AI Engineering is a new technology. Postings for roles that build applications on language models (AI engineer, LLM, generative AI, agents) are counted under AI Engineering from this date. They were counted under Data Science & ML before, which explains the drop in that series.

## Reuse

Free to quote and republish, with a link to the source page ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).

Suggested credit: Source: SharpSkill, developer job market, 2026-12-07. https://sharpskill.dev/en/jobs

## Pages

Technologies: [DevOps](https://sharpskill.dev/en/jobs/devops) · [Data Science & ML](https://sharpskill.dev/en/jobs/data-science) · [Data Engineering](https://sharpskill.dev/en/jobs/data-engineering) · [Data Analytics](https://sharpskill.dev/en/jobs/data-analytics) · [AI Engineering](https://sharpskill.dev/en/jobs/ai-engineering) · [.NET](https://sharpskill.dev/en/jobs/dotnet) · [Spring Boot](https://sharpskill.dev/en/jobs/spring-boot) · [React / Next.js](https://sharpskill.dev/en/jobs/react-next) · [Android](https://sharpskill.dev/en/jobs/android) · [Django](https://sharpskill.dev/en/jobs/django) · [iOS](https://sharpskill.dev/en/jobs/ios) · [Node.js / NestJS](https://sharpskill.dev/en/jobs/node-nestjs) · [Go](https://sharpskill.dev/en/jobs/go) · [Angular](https://sharpskill.dev/en/jobs/angular) · [Ruby on Rails](https://sharpskill.dev/en/jobs/ruby-on-rails) · [Laravel](https://sharpskill.dev/en/jobs/laravel) · [React Native](https://sharpskill.dev/en/jobs/react-native) · [Rust](https://sharpskill.dev/en/jobs/rust) · [Vue.js / Nuxt.js](https://sharpskill.dev/en/jobs/vue-nuxt) · [Symfony](https://sharpskill.dev/en/jobs/symfony) · [Flutter](https://sharpskill.dev/en/jobs/flutter)

Countries: [United States](https://sharpskill.dev/en/jobs/country/us) · [France](https://sharpskill.dev/en/jobs/country/fr) · [United Kingdom](https://sharpskill.dev/en/jobs/country/gb) · [Ukraine](https://sharpskill.dev/en/jobs/country/ua) · [Germany](https://sharpskill.dev/en/jobs/country/de) · [India](https://sharpskill.dev/en/jobs/country/in) · [Netherlands](https://sharpskill.dev/en/jobs/country/nl) · [Brazil](https://sharpskill.dev/en/jobs/country/br) · [Canada](https://sharpskill.dev/en/jobs/country/ca) · [Spain](https://sharpskill.dev/en/jobs/country/es) · [Switzerland](https://sharpskill.dev/en/jobs/country/ch) · [Poland](https://sharpskill.dev/en/jobs/country/pl) · [Mexico](https://sharpskill.dev/en/jobs/country/mx) · [Portugal](https://sharpskill.dev/en/jobs/country/pt) · [Romania](https://sharpskill.dev/en/jobs/country/ro) · [Philippines](https://sharpskill.dev/en/jobs/country/ph) · [Argentina](https://sharpskill.dev/en/jobs/country/ar) · [Chile](https://sharpskill.dev/en/jobs/country/cl) · [Singapore](https://sharpskill.dev/en/jobs/country/sg) · [Colombia](https://sharpskill.dev/en/jobs/country/co) · [China](https://sharpskill.dev/en/jobs/country/cn) · [Ireland](https://sharpskill.dev/en/jobs/country/ie) · [Australia](https://sharpskill.dev/en/jobs/country/au) · [Israel](https://sharpskill.dev/en/jobs/country/il) · [South Africa](https://sharpskill.dev/en/jobs/country/za) · [Vietnam](https://sharpskill.dev/en/jobs/country/vn) · [Italy](https://sharpskill.dev/en/jobs/country/it) · [Belgium](https://sharpskill.dev/en/jobs/country/be) · [Japan](https://sharpskill.dev/en/jobs/country/jp) · [Sweden](https://sharpskill.dev/en/jobs/country/se) · [Bulgaria](https://sharpskill.dev/en/jobs/country/bg) · [Morocco](https://sharpskill.dev/en/jobs/country/ma) · [Pakistan](https://sharpskill.dev/en/jobs/country/pk) · [Uruguay](https://sharpskill.dev/en/jobs/country/uy) · [Serbia](https://sharpskill.dev/en/jobs/country/rs) · [United Arab Emirates](https://sharpskill.dev/en/jobs/country/ae)
