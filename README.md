# German Economics Dataset
[![CI](https://github.com/kleinnconrad/dataset.economics.germany/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/kleinnconrad/dataset.economics.germany/actions/workflows/ci.yml)

A dataset of the German economy for economic analysis and prediction. A pipeline in GitHub Actions runs twice a week (Tuesdays and Fridays). It collects statistical series (GDP, prices and inflation, interest rates, commodity prices, electricity, labour market, production, surveys including shortages), the public attention to large companies, and the economic news of German outlets and the press releases of economic institutions and companies. It labels the news and press releases with Claude (`claude-sonnet-5-6`) and stores everything as partitioned JSON files in this repository. Statistical series are stored as vintages, so that every past state of a revised series can be reconstructed.

The repository [kleinnconrad/dataset.monitoring](https://github.com/kleinnconrad/dataset.monitoring) monitors this dataset together with the other dataset repositories. Its [site](https://kleinnconrad.github.io/dataset.monitoring/), rebuilt once a week, shows whether each pipeline is healthy and up to date, lists the tables with their columns, and runs SQL queries in the browser on the records of the last 14 days; the tables of this dataset are in the schema `economics`.

## Table of Contents
- [Variable Overview](#variable-overview)
- [Dataset Overview](#dataset-overview)
- [Datasets](#datasets)
  - [Statistical Series and Vintages](#statistical-series-and-vintages)
  - [News Items and Press Releases](#news-items-and-press-releases)
- [Correlation with Other Datasets](#correlation-with-other-datasets)
- [Data Model](#data-model)
- [Example Records](#example-records)
- [Sources and Fetch Rules](#sources-and-fetch-rules)
- [Pipeline](#pipeline)
- [Data Files](#data-files)
- [Workflows](#workflows)
- [Configuration](#configuration)
- [Running Locally](#running-locally)
- [Continuous Integration](#continuous-integration)
- [Setup](#setup)
- [Sources and Attribution](#sources-and-attribution)

## Variable Overview

The table lists the variables that carry content and the dataset (table) that stores them. Statistical series are grouped by topic: every concept of a topic is stored per country or area as a series `<concept>.<geo>` in `economic_series`, with its values by period in the field `values`; the example names a series, a period, the value and the unit. All series are listed in the [Dataset Overview](#dataset-overview) and in [config/series.toml](config/series.toml). Not listed are the fields that every record has, the series catalog, ids that link the datasets, keys of the providers, URLs, external identifiers (ISIN, Wikidata), coverage dates and the bookkeeping of revisions and annotations; all fields are in the [Data Model](#data-model).

| Variable | Table | Description | Example |
|---|---|---|---|
| Series of topic `output_and_demand` | `economic_series` | GDP (real change on the previous quarter and year, real and nominal level), household and government consumption, fixed investment, exports and imports; quarterly; GDP growth for DE, EA, FR, IT, ES, NL, PL and AT | `gdp_real_qoq.DE` 2026-Q2: `0.3` (percent change on the previous quarter) |
| Series of topic `production_and_orders` | `economic_series` | Production in industry, manufacturing (total, automotive, chemicals, machinery, basic metals) and construction, manufacturing new orders (domestic, foreign, without large orders), retail sales volume; monthly; capacity utilization in industry, quarterly | `industrial_production_index.DE` 2026-08: `90.7` (index, 2021 = 100) |
| Series of topic `high_frequency_activity` | `economic_series` | Truck toll mileage index (daily) and weekly activity index of the Bundesbank | `weekly_activity_index.DE` 2026-W42: `0.1967` (percent) |
| Series of topic `prices` | `economic_series` | HICP (headline, core, energy, food, services, non-energy goods) and national CPI, producer and import prices, electricity and gas prices for households and industry; monthly, energy prices half-yearly | `hicp_inflation_yoy.DE` 2026-09: `3.3` (percent change on the same month of the previous year) |
| Series of topic `wages_and_labour_costs` | `economic_series` | Index of negotiated wages (monthly), change of the labour cost index (quarterly) | `negotiated_wages_index.DE` 2026-08: `113.7` (index, 2020 = 100) |
| Series of topic `labour_market` | `economic_series` | Registered unemployed, registered unemployment rate and vacancies, short-time workers, employment, unemployment rate (ILO) total and of young people, job vacancy rate | `unemployment_rate.DE` 2026-08: `4.0` (percent of the labour force) |
| Series of topic `interest_rates` | `economic_series` | ECB key rates, euro short-term rate, Euribor, yields of AAA euro area and German Federal securities (2 to 30 years), long-term interest rates, rates of new mortgage and corporate loans, expected real rate | `bund_yield_10y.DE` 2026-10-23: `3.39` (percent per annum) |
| Series of topic `money_and_credit` | `economic_series` | Growth of the money supply M3 and of loans to non-financial corporations | `m3_growth.EA` 2026-08: `3.489572442704003` (percent change on the same month of the previous year) |
| Series of topic `exchange_rates` | `economic_series` | ECB reference rates of the euro against the US dollar, yuan renminbi, pound sterling, Swiss franc and yen; daily | `eur_usd.EA` 2026-10-23: `1.1193` (US dollar per euro) |
| Series of topic `financial_stress` | `economic_series` | Composite Indicator of Systemic Stress (CISS) of the ECB; daily | `systemic_stress_index.DE` 2026-10-22: `0.032584226541109484` (index, 0 to 1) |
| Series of topic `public_finances` | `economic_series` | Government debt and government balance in percent of GDP; quarterly | `government_debt_ratio.DE` 2026-Q2: `63.4` (percent of GDP) |
| Series of topic `trade` | `economic_series` | Value of goods exports and imports and the trade balance; monthly | `goods_trade_balance.DE` 2026-08: `18629.4` (million euro) |
| Series of topic `sentiment_and_surveys` | `economic_series` | Economic sentiment indicator, confidence of industry, services, retail, construction and consumers, expectations of firms and consumers on production, prices, employment and unemployment; monthly | `consumer_confidence.DE` 2026-09: `-14.5` (balance of positive and negative answers) |
| Series of topic `shortages` | `economic_series` | Share of firms in industry, services and construction whose activity is limited by material or equipment, labour, demand or financial constraints | `industry_limited_by_labour.DE` 2026-Q3: `16.4` (percent of firms) |
| Series of topic `housing` | `economic_series` | House price index and its change on the previous year; quarterly | `house_prices_yoy.DE` 2026-Q2: `0.6` (percent change on the same quarter of the previous year) |
| Series of topic `business_demography` | `economic_series` | Indices of bankruptcy declarations and business registrations; monthly | `bankruptcy_declarations_index.DE` 2026-07: `197.5` (index, 2021 = 100) |
| Series of topic `commodities` | `economic_series` | World prices of energy, metals, agricultural products and fertilizers and the commodity price indices of the World Bank; monthly | `brent_crude_oil_price.WLD` 2026-09: `116.8` (US dollar per barrel) |
| Series of topic `energy` | `economic_series` | German electricity market: day-ahead price, grid load, residual load and generation by energy source; daily | `day_ahead_power_price.DE` 2026-10-24: `30.12` (euro per MWh) |
| `name` | `companies` | Name of the company or corporate group | `Commerzbank` |
| `sector` | `companies` | Main sector of the company | `Automotive` |
| `country` | `companies` | Country of the headquarters (ISO 3166-1 alpha-2) | `DE` |
| `listed` | `companies` | Shares listed on a stock exchange | `true` |
| `daily_views` | `wikipedia_pageviews` | Views by people per day of the German Wikipedia article of a company of the registry | `{"2026-10-23": 402, "2026-10-24": 446}` |
| `outlet_id` | `news_items` | Outlet that published the article | `handelsblatt` |
| `outlet_type` | `news_items` | Type of the outlet | `business_daily` |
| `owner_group` | `news_items` | Publisher group of the outlet, or `public` | `Axel Springer` |
| `home_state` | `news_items` | State of a regional outlet (ISO 3166-2) | `DE-NW` |
| `outlet_sector` | `news_items` | Sector of a trade publication | `Aviation` |
| `title` | `news_items` | Title of the article | `Verdi ruft bundesweit zu Warnstreiks bei privaten Banken auf` |
| `published_at` | `news_items` | Publication time (UTC) | `2026-10-22T07:00:00Z` |
| `updated_at` | `news_items` | Last modification time (UTC) | `2026-10-25T11:14:29Z` |
| `section` | `news_items` | Section of the outlet | `Wirtschaft` |
| `feed_categories` | `news_items` | Categories of the item in the feed | `["Wirtschaft"]` |
| `keywords` | `news_items` | Keywords of the article page or news sitemap | `["Pflegereform", "Pflegeversicherung", "Pflege"]` |
| `jsonld_type` | `news_items` | schema.org type of the page, e.g. news or opinion | `NewsArticle` |
| `is_agency_copy` | `news_items` | Credited to a news agency | `false` |
| `author_count` | `news_items` | Number of named authors (names are not stored) | `1` |
| `word_count` | `news_items` | Word count of the article | `848` |
| `is_paywalled` | `news_items` | Not accessible for free | `true` |
| `has_video` | `news_items` | Page embeds a video | `false` |
| `press_source_id` | `press_releases` | Institution, association, union or company that issued the release | `bundesbank` |
| `actor_type` | `press_releases` | Type of the issuer | `central_bank` |
| `jurisdiction` | `press_releases` | Level of the issuer: DE, a state, EU or INT | `DE` |
| `title` | `press_releases` | Title of the release | `Ergebnisse der EZB-Umfrage zu den Verbrauchererwartungen: September 2026` |
| `published_at` | `press_releases` | Publication time (UTC) | `2026-10-22T07:40:00Z` |
| `feed_categories` | `press_releases` | Categories of the item in the feed | `["Tarifmeldung"]` |
| `is_economic` | `text_annotations` | Item is about the economy | `true` |
| `topic` | `text_annotations` | Main economic topic | `Corporate strategy and results` |
| `topics_secondary` | `text_annotations` | Up to two further topics | `["Industry and manufacturing"]` |
| `issue_detail` | `text_annotations` | Specific issue in a few words | `Hafen-Finanzierung` |
| `article_type` | `text_annotations` | Form of the item: news, opinion, interview, analysis and others | `News` |
| `sectors` | `text_annotations` | Sectors the item is mainly about | `["Automotive"]` |
| `mentioned_companies` | `text_annotations` | Registry ids of the named companies | `["volkswagen"]` |
| `company_roles` | `text_annotations` | Role of each named company: subject, affected or commentator | `{"volkswagen": "Subject"}` |
| `company_tone` | `text_annotations` | Tone toward each named company | `{"volkswagen": "Negative"}` |
| `other_companies` | `text_annotations` | Named companies that are not in the registry | `["Ryanair"]` |
| `institutions` | `text_annotations` | Institutions that act, decide or comment | `["Federal government"]` |
| `countries` | `text_annotations` | Countries the item is mainly about (ISO 3166-1 alpha-2) | `["US", "DE"]` |
| `states_concerned` | `text_annotations` | German states the item is mainly about | `["DE-NW"]` |
| `event_types` | `text_annotations` | Economic events reported | `["Investment or expansion"]` |
| `event_status` | `text_annotations` | Stage of the main event | `Announced or planned` |
| `indicators` | `text_annotations` | Reported indicators with their direction | `{"Energy prices": "Rising"}` |
| `commodities` | `text_annotations` | Discussed commodities with the direction of their price | `{"Electricity": "Rising", "Natural gas": "Rising"}` |
| `shortages` | `text_annotations` | Reported shortages | `["Skilled workers"]` |
| `overall_tone` | `text_annotations` | Overall tone of the item | `Negative` |
| `economic_outlook` | `text_annotations` | Expected development as stated in the item | `Deteriorating` |
| `mentions_uncertainty` | `text_annotations` | Economic or economic policy uncertainty mentioned | `false` |
| `mentions_recession` | `text_annotations` | Recession mentioned | `false` |
| `policy_level` | `text_annotations` | Main level of economic policy addressed | `Federal` |
| `government_involved` | `text_annotations` | A government or its members act or are addressed | `true` |
| `frame` | `text_annotations` | Dominant news frame (Semetko and Valkenburg) | `Economic consequences` |
| `upcoming_events` | `text_annotations` | Future events with type and date | `[{"date": "2026-10-27", "event_type": "Earnings report"}]` |
| `communication_type` | `text_annotations` | Purpose of a press release; `Not applicable` for news | `Statistical release` |

## Dataset Overview
<!-- DATASET_OVERVIEW_START -->
**Last updated:** 2026-12-29 08:27 UTC

| Dataset | Records | Items | Files | Observed | Content |
|---|---|---|---|---|---|
| `economic_series` | 1,152 | 238 | 20 | 2026-10-25 to 2026-12-29 | A vintage of a statistical series: all values at the first observation, then the added, revised and removed periods. |
| `series_catalog` | 238 | 238 | 1 | 2026-10-25 to 2026-10-25 | An entry of the series catalog, recorded when it appears or changes. |
| `news_items` | 32,056 | 32,029 | 20 | 2026-10-25 to 2026-12-29 | Metadata of one news article. The text is not stored. |
| `press_releases` | 1,271 | 1,265 | 20 | 2026-10-25 to 2026-12-29 | Metadata of one press release. The text is not stored. |
| `text_annotations` | 8,693 | 8,693 | 20 | 2026-10-25 to 2026-12-29 | Labels of one news article or press release, assigned by a language model. |
| `companies` | 110 | 110 | 1 | 2026-10-25 to 2026-10-25 | An entry of the company registry, recorded when it appears or changes. |
| `wikipedia_pageviews` | 1,100 | 1,100 | 10 | 2026-10-25 to 2026-12-29 | Daily views of the German Wikipedia article of a registered company. |

**Runs**

- **Latest run:** 2026-12-29 08:13 UTC (normal)
  - `bundesbank`: ok (economic_series 5)
  - `commodities`: ok
  - `companies`: ok
  - `ecb`: ok (economic_series 10)
  - `electricity`: ok (economic_series 14)
  - `eurostat`: ok
  - `feeds`: ok (news_items 1,081, press_releases 8, text_annotations 400)
  - `series_catalog`: ok
  - `wikipedia_pageviews`: ok (wikipedia_pageviews 110)

**Statistical series**

- **Active series:** 238 (eurostat 143, worldbank_cmo 35, ecb 27, bundesbank 19, smard 14); with stored values: 238

<details>
<summary>Series: latest period and number of revisions</summary>

| Series | Topic | Frequency | Unit | First period | Latest period | Periods | Revisions |
|---|---|---|---|---|---|---|---|
| `bankruptcy_declarations_index.DE` | business demography | M | index, 2021 = 100 | 2015-01 | 2026-09 | 141 | 3 |
| `business_registrations_index.DE` | business demography | M | index, 2021 = 100 | 2015-01 | 2026-09 | 141 | 3 |
| `aluminium_price.WLD` | commodities | M | US dollar per metric ton | 1960-01 | 2026-11 | 803 | 2 |
| `brent_crude_oil_price.WLD` | commodities | M | US dollar per barrel | 1960-01 | 2026-11 | 803 | 2 |
| `coal_australia_price.WLD` | commodities | M | US dollar per metric ton | 1970-01 | 2026-11 | 683 | 2 |
| `cocoa_price.WLD` | commodities | M | US dollar per kilogram | 1960-01 | 2026-11 | 803 | 2 |
| `coffee_arabica_price.WLD` | commodities | M | US dollar per kilogram | 1960-01 | 2026-11 | 803 | 2 |
| `commodity_price_index_agriculture.WLD` | commodities | M | index, 2010 = 100 (nominal US dollars) | 1960-01 | 2026-11 | 803 | 2 |
| `commodity_price_index_base_metals.WLD` | commodities | M | index, 2010 = 100 (nominal US dollars) | 1960-01 | 2026-11 | 803 | 2 |
| `commodity_price_index_energy.WLD` | commodities | M | index, 2010 = 100 (nominal US dollars) | 1960-01 | 2026-11 | 803 | 2 |
| `commodity_price_index_fertilizers.WLD` | commodities | M | index, 2010 = 100 (nominal US dollars) | 1960-01 | 2026-11 | 803 | 2 |
| `commodity_price_index_food.WLD` | commodities | M | index, 2010 = 100 (nominal US dollars) | 1960-01 | 2026-11 | 803 | 2 |
| `commodity_price_index_metals_minerals.WLD` | commodities | M | index, 2010 = 100 (nominal US dollars) | 1960-01 | 2026-11 | 803 | 2 |
| `commodity_price_index_non_energy.WLD` | commodities | M | index, 2010 = 100 (nominal US dollars) | 1960-01 | 2026-11 | 803 | 2 |
| `commodity_price_index_precious_metals.WLD` | commodities | M | index, 2010 = 100 (nominal US dollars) | 1960-01 | 2026-11 | 803 | 2 |
| `commodity_price_index_total.WLD` | commodities | M | index, 2010 = 100 (nominal US dollars) | 1960-01 | 2026-11 | 803 | 2 |
| `copper_price.WLD` | commodities | M | US dollar per metric ton | 1960-01 | 2026-11 | 803 | 2 |
| `cotton_price.WLD` | commodities | M | US dollar per kilogram | 1960-01 | 2026-11 | 803 | 2 |
| `crude_oil_average_price.WLD` | commodities | M | US dollar per barrel | 1960-01 | 2026-11 | 803 | 2 |
| `dap_fertilizer_price.WLD` | commodities | M | US dollar per metric ton | 1967-01 | 2026-11 | 719 | 2 |
| `gold_price.WLD` | commodities | M | US dollar per troy ounce | 1960-01 | 2026-11 | 803 | 2 |
| `iron_ore_price.WLD` | commodities | M | US dollar per dry metric ton unit | 1960-01 | 2026-11 | 803 | 2 |
| `lead_price.WLD` | commodities | M | US dollar per metric ton | 1960-01 | 2026-11 | 803 | 2 |
| `maize_price.WLD` | commodities | M | US dollar per metric ton | 1960-01 | 2026-11 | 803 | 2 |
| `natural_gas_europe_price.WLD` | commodities | M | US dollar per million British thermal units | 1960-01 | 2026-11 | 803 | 2 |
| `natural_gas_us_price.WLD` | commodities | M | US dollar per million British thermal units | 1960-01 | 2026-11 | 803 | 2 |
| `nickel_price.WLD` | commodities | M | US dollar per metric ton | 1960-01 | 2026-11 | 803 | 2 |
| `palm_oil_price.WLD` | commodities | M | US dollar per metric ton | 1960-01 | 2026-11 | 803 | 2 |
| `platinum_price.WLD` | commodities | M | US dollar per troy ounce | 1960-01 | 2026-11 | 803 | 2 |
| `potassium_chloride_price.WLD` | commodities | M | US dollar per metric ton | 1960-01 | 2026-11 | 803 | 2 |
| `silver_price.WLD` | commodities | M | US dollar per troy ounce | 1960-01 | 2026-11 | 803 | 2 |
| `soybeans_price.WLD` | commodities | M | US dollar per metric ton | 1960-01 | 2026-11 | 803 | 2 |
| `sugar_world_price.WLD` | commodities | M | US dollar per kilogram | 1960-01 | 2026-11 | 803 | 2 |
| `tin_price.WLD` | commodities | M | US dollar per metric ton | 1960-01 | 2026-11 | 803 | 2 |
| `urea_price.WLD` | commodities | M | US dollar per metric ton | 1960-01 | 2026-11 | 803 | 2 |
| `wheat_price.WLD` | commodities | M | US dollar per metric ton | 1960-01 | 2026-11 | 803 | 2 |
| `zinc_price.WLD` | commodities | M | US dollar per metric ton | 1960-01 | 2026-11 | 803 | 2 |
| `day_ahead_power_price.DE` | energy | D | euro per MWh | 2018-10-01 | 2026-12-28 | 3,011 | 19 |
| `grid_load.DE` | energy | D | MWh per day | 2015-01-01 | 2026-12-28 | 4,380 | 19 |
| `power_generation_biomass.DE` | energy | D | MWh per day | 2015-01-01 | 2026-12-28 | 4,380 | 19 |
| `power_generation_hard_coal.DE` | energy | D | MWh per day | 2015-01-01 | 2026-12-28 | 4,380 | 19 |
| `power_generation_hydro.DE` | energy | D | MWh per day | 2015-01-01 | 2026-12-28 | 4,380 | 19 |
| `power_generation_lignite.DE` | energy | D | MWh per day | 2015-01-01 | 2026-12-28 | 4,380 | 19 |
| `power_generation_natural_gas.DE` | energy | D | MWh per day | 2015-01-01 | 2026-12-28 | 4,380 | 19 |
| `power_generation_other_conventional.DE` | energy | D | MWh per day | 2015-01-01 | 2026-12-28 | 4,380 | 19 |
| `power_generation_other_renewable.DE` | energy | D | MWh per day | 2015-01-01 | 2026-12-28 | 4,379 | 19 |
| `power_generation_pumped_storage.DE` | energy | D | MWh per day | 2015-01-01 | 2026-12-28 | 4,376 | 19 |
| `power_generation_solar.DE` | energy | D | MWh per day | 2015-01-01 | 2026-12-26 | 4,378 | 19 |
| `power_generation_wind_offshore.DE` | energy | D | MWh per day | 2015-01-01 | 2026-12-26 | 4,378 | 19 |
| `power_generation_wind_onshore.DE` | energy | D | MWh per day | 2015-01-01 | 2026-12-26 | 4,378 | 19 |
| `residual_load.DE` | energy | D | MWh per day | 2015-01-01 | 2026-12-26 | 4,378 | 19 |
| `eur_chf.EA` | exchange rates | D | Swiss franc per euro | 1999-01-04 | 2026-12-28 | 7,166 | 19 |
| `eur_cny.EA` | exchange rates | D | yuan renminbi per euro | 2000-01-13 | 2026-12-28 | 6,899 | 19 |
| `eur_gbp.EA` | exchange rates | D | pound sterling per euro | 1999-01-04 | 2026-12-28 | 7,166 | 19 |
| `eur_jpy.EA` | exchange rates | D | yen per euro | 1999-01-04 | 2026-12-28 | 7,166 | 19 |
| `eur_usd.EA` | exchange rates | D | US dollar per euro | 1999-01-04 | 2026-12-28 | 7,166 | 19 |
| `systemic_stress_index.DE` | financial stress | D | index (0 to 1) | 1980-01-04 | 2026-12-25 | 12,258 | 18 |
| `systemic_stress_index.EA` | financial stress | D | index (0 to 1) | 1980-01-03 | 2026-12-25 | 12,265 | 18 |
| `truck_toll_mileage_index.DE` | high frequency activity | D | index, 2021 = 100 | 2008-01-01 | 2026-12-18 | 6,927 | 9 |
| `weekly_activity_index.DE` | high frequency activity | W | percent | 2004-W27 | 2026-W52 | 1,174 | 10 |
| `house_price_index.DE` | housing | Q | index, 2015 = 100 | 2005-Q1 | 2026-Q2 | 86 | 0 |
| `house_prices_yoy.DE` | housing | Q | percent change on the same quarter of the previous year | 2006-Q1 | 2026-Q2 | 82 | 0 |
| `house_prices_yoy.EA` | housing | Q | percent change on the same quarter of the previous year | 2006-Q1 | 2026-Q2 | 82 | 0 |
| `bund_yield_10y.DE` | interest rates | D | percent per annum | 1997-08-07 | 2026-12-28 | 7,460 | 20 |
| `bund_yield_2y.DE` | interest rates | D | percent per annum | 1997-08-07 | 2026-12-28 | 7,460 | 20 |
| `bund_yield_30y.DE` | interest rates | D | percent per annum | 2000-08-01 | 2026-12-28 | 6,708 | 20 |
| `bund_yield_5y.DE` | interest rates | D | percent per annum | 1997-08-07 | 2026-12-28 | 7,460 | 20 |
| `corporate_loan_rate_new_business.DE` | interest rates | M | percent per annum | 2000-01 | 2026-10 | 322 | 2 |
| `corporate_loan_rate_new_business.EA` | interest rates | M | percent per annum | 2000-01 | 2026-10 | 322 | 2 |
| `ecb_deposit_facility_rate.EA` | interest rates | D | percent per annum | 1999-01-01 | 2026-12-23 | 70 | 1 |
| `ecb_main_refinancing_rate.EA` | interest rates | D | percent per annum | 1999-01-01 | 2026-12-23 | 49 | 1 |
| `ecb_marginal_lending_rate.EA` | interest rates | D | percent per annum | 1999-01-01 | 2026-12-23 | 70 | 1 |
| `euribor_12m.EA` | interest rates | M | percent per annum | 1994-01 | 2026-11 | 395 | 2 |
| `euribor_3m.EA` | interest rates | M | percent per annum | 1994-01 | 2026-11 | 395 | 2 |
| `euro_area_aaa_yield_10y.EA` | interest rates | D | percent per annum | 2004-09-06 | 2026-12-24 | 5,703 | 19 |
| `euro_area_aaa_yield_2y.EA` | interest rates | D | percent per annum | 2004-09-06 | 2026-12-24 | 5,703 | 19 |
| `euro_short_term_rate.EA` | interest rates | D | percent per annum | 2019-10-01 | 2026-12-28 | 1,855 | 19 |
| `expected_real_rate_10y.DE` | interest rates | M | percent per annum | 1989-10 | 2026-12 | 447 | 2 |
| `long_term_interest_rate.DE` | interest rates | M | percent per annum | 1990-01 | 2026-11 | 443 | 2 |
| `long_term_interest_rate.ES` | interest rates | M | percent per annum | 1991-11 | 2026-11 | 421 | 3 |
| `long_term_interest_rate.FR` | interest rates | M | percent per annum | 1986-01 | 2026-11 | 491 | 2 |
| `long_term_interest_rate.IT` | interest rates | M | percent per annum | 1991-03 | 2026-11 | 429 | 2 |
| `long_term_interest_rate.NL` | interest rates | M | percent per annum | 1986-04 | 2026-11 | 488 | 2 |
| `mortgage_rate_new_business.DE` | interest rates | M | percent per annum | 2003-01 | 2026-10 | 286 | 2 |
| `mortgage_rate_new_business.EA` | interest rates | M | percent per annum | 2003-01 | 2026-10 | 286 | 2 |
| `employment_persons.DE` | labour market | M | thousand persons | 1991-01 | 2026-10 | 430 | 2 |
| `employment_qoq.DE` | labour market | Q | percent change on the previous quarter | 1991-Q2 | 2026-Q3 | 142 | 1 |
| `employment_qoq.EA` | labour market | Q | percent change on the previous quarter | 1995-Q2 | 2026-Q3 | 126 | 2 |
| `job_vacancy_rate.DE` | labour market | Q | percent of occupied and vacant posts | 2006-Q1 | 2026-Q3 | 83 | 1 |
| `job_vacancy_rate.EA` | labour market | Q | percent of occupied and vacant posts | 2006-Q1 | 2026-Q3 | 83 | 1 |
| `registered_unemployed.DE` | labour market | M | thousand persons | 1991-12 | 2026-11 | 420 | 2 |
| `registered_unemployment_rate.DE` | labour market | M | percent of the civilian labour force | 1991-12 | 2026-11 | 420 | 2 |
| `registered_vacancies.DE` | labour market | M | thousand | 2000-01 | 2026-11 | 323 | 2 |
| `short_time_workers.DE` | labour market | M | persons | 1995-01 | 2026-09 | 381 | 2 |
| `unemployment_rate.AT` | labour market | M | percent of the labour force | 1995-01 | 2026-10 | 382 | 2 |
| `unemployment_rate.DE` | labour market | M | percent of the labour force | 1991-01 | 2026-10 | 430 | 2 |
| `unemployment_rate.EA` | labour market | M | percent of the labour force | 2000-01 | 2026-10 | 322 | 2 |
| `unemployment_rate.ES` | labour market | M | percent of the labour force | 1986-04 | 2026-10 | 487 | 2 |
| `unemployment_rate.FR` | labour market | M | percent of the labour force | 1983-01 | 2026-10 | 526 | 2 |
| `unemployment_rate.IT` | labour market | M | percent of the labour force | 1983-01 | 2026-10 | 526 | 2 |
| `unemployment_rate.NL` | labour market | M | percent of the labour force | 1983-01 | 2026-11 | 527 | 2 |
| `unemployment_rate.PL` | labour market | M | percent of the labour force | 1997-01 | 2026-10 | 358 | 2 |
| `youth_unemployment_rate.DE` | labour market | M | percent of the labour force | 1991-01 | 2026-10 | 430 | 2 |
| `youth_unemployment_rate.EA` | labour market | M | percent of the labour force | 2000-01 | 2026-10 | 322 | 2 |
| `corporate_loans_growth.DE` | money and credit | M | percent change on the same month of the previous year | 2004-01 | 2026-10 | 274 | 2 |
| `corporate_loans_growth.EA` | money and credit | M | percent change on the same month of the previous year | 2004-01 | 2026-10 | 274 | 2 |
| `m3_growth.EA` | money and credit | M | percent change on the same month of the previous year | 1981-01 | 2026-10 | 550 | 2 |
| `exports_real_qoq.DE` | output and demand | Q | percent change on the previous quarter | 1991-Q2 | 2026-Q3 | 142 | 1 |
| `fixed_investment_real_qoq.DE` | output and demand | Q | percent change on the previous quarter | 1991-Q2 | 2026-Q3 | 142 | 1 |
| `gdp_nominal_level.DE` | output and demand | Q | million euro, current prices | 1991-Q1 | 2026-Q3 | 143 | 2 |
| `gdp_real_level.DE` | output and demand | Q | million euro, chain-linked volumes (2020) | 1991-Q1 | 2026-Q3 | 143 | 2 |
| `gdp_real_level.EA` | output and demand | Q | million euro, chain-linked volumes (2020) | 1995-Q1 | 2026-Q3 | 127 | 3 |
| `gdp_real_qoq.AT` | output and demand | Q | percent change on the previous quarter | 1995-Q2 | 2026-Q3 | 126 | 2 |
| `gdp_real_qoq.DE` | output and demand | Q | percent change on the previous quarter | 1991-Q2 | 2026-Q3 | 142 | 2 |
| `gdp_real_qoq.EA` | output and demand | Q | percent change on the previous quarter | 1995-Q2 | 2026-Q3 | 126 | 2 |
| `gdp_real_qoq.ES` | output and demand | Q | percent change on the previous quarter | 1995-Q2 | 2026-Q3 | 126 | 2 |
| `gdp_real_qoq.FR` | output and demand | Q | percent change on the previous quarter | 1980-Q2 | 2026-Q3 | 186 | 2 |
| `gdp_real_qoq.IT` | output and demand | Q | percent change on the previous quarter | 1996-Q2 | 2026-Q3 | 122 | 2 |
| `gdp_real_qoq.NL` | output and demand | Q | percent change on the previous quarter | 1996-Q2 | 2026-Q3 | 122 | 1 |
| `gdp_real_qoq.PL` | output and demand | Q | percent change on the previous quarter | 1995-Q2 | 2026-Q3 | 126 | 1 |
| `gdp_real_yoy.AT` | output and demand | Q | percent change on the same quarter of the previous year | 1996-Q1 | 2026-Q3 | 123 | 2 |
| `gdp_real_yoy.DE` | output and demand | Q | percent change on the same quarter of the previous year | 1992-Q1 | 2026-Q3 | 139 | 2 |
| `gdp_real_yoy.EA` | output and demand | Q | percent change on the same quarter of the previous year | 1996-Q1 | 2026-Q3 | 123 | 2 |
| `gdp_real_yoy.ES` | output and demand | Q | percent change on the same quarter of the previous year | 1996-Q1 | 2026-Q3 | 123 | 1 |
| `gdp_real_yoy.FR` | output and demand | Q | percent change on the same quarter of the previous year | 1981-Q1 | 2026-Q3 | 183 | 2 |
| `gdp_real_yoy.IT` | output and demand | Q | percent change on the same quarter of the previous year | 1997-Q1 | 2026-Q3 | 119 | 2 |
| `gdp_real_yoy.NL` | output and demand | Q | percent change on the same quarter of the previous year | 1997-Q1 | 2026-Q3 | 119 | 1 |
| `gdp_real_yoy.PL` | output and demand | Q | percent change on the same quarter of the previous year | 1996-Q1 | 2026-Q3 | 123 | 1 |
| `government_consumption_real_qoq.DE` | output and demand | Q | percent change on the previous quarter | 1991-Q2 | 2026-Q3 | 142 | 1 |
| `household_consumption_real_qoq.DE` | output and demand | Q | percent change on the previous quarter | 1991-Q2 | 2026-Q3 | 142 | 1 |
| `imports_real_qoq.DE` | output and demand | Q | percent change on the previous quarter | 1991-Q2 | 2026-Q3 | 142 | 1 |
| `cpi_index.DE` | prices | M | index, 2020 = 100 | 1991-01 | 2026-11 | 431 | 3 |
| `cpi_inflation_yoy.DE` | prices | M | percent change on the same month of the previous year | 1949-06 | 2026-11 | 930 | 2 |
| `hicp_core_inflation_yoy.DE` | prices | M | percent change on the same month of the previous year | 1997-01 | 2026-11 | 359 | 2 |
| `hicp_core_inflation_yoy.EA` | prices | M | percent change on the same month of the previous year | 2000-12 | 2026-11 | 312 | 3 |
| `hicp_energy_inflation_yoy.DE` | prices | M | percent change on the same month of the previous year | 1997-01 | 2026-11 | 359 | 3 |
| `hicp_energy_inflation_yoy.EA` | prices | M | percent change on the same month of the previous year | 1997-01 | 2026-11 | 359 | 4 |
| `hicp_food_inflation_yoy.DE` | prices | M | percent change on the same month of the previous year | 1997-01 | 2026-11 | 359 | 2 |
| `hicp_food_inflation_yoy.EA` | prices | M | percent change on the same month of the previous year | 1997-01 | 2026-11 | 359 | 4 |
| `hicp_index.DE` | prices | M | index, 2025 = 100 | 1996-01 | 2026-11 | 371 | 3 |
| `hicp_index.EA` | prices | M | index, 2025 = 100 | 1996-01 | 2026-11 | 371 | 4 |
| `hicp_inflation_mom.DE` | prices | M | percent change on the previous month | 1996-02 | 2026-11 | 370 | 2 |
| `hicp_inflation_mom.EA` | prices | M | percent change on the previous month | 1996-02 | 2026-11 | 370 | 3 |
| `hicp_inflation_yoy.AT` | prices | M | percent change on the same month of the previous year | 1997-01 | 2026-11 | 359 | 3 |
| `hicp_inflation_yoy.DE` | prices | M | percent change on the same month of the previous year | 1997-01 | 2026-11 | 359 | 3 |
| `hicp_inflation_yoy.EA` | prices | M | percent change on the same month of the previous year | 1997-01 | 2026-11 | 359 | 2 |
| `hicp_inflation_yoy.ES` | prices | M | percent change on the same month of the previous year | 1997-01 | 2026-11 | 359 | 2 |
| `hicp_inflation_yoy.FR` | prices | M | percent change on the same month of the previous year | 1997-01 | 2026-11 | 359 | 4 |
| `hicp_inflation_yoy.IT` | prices | M | percent change on the same month of the previous year | 1997-01 | 2026-11 | 359 | 2 |
| `hicp_inflation_yoy.NL` | prices | M | percent change on the same month of the previous year | 1997-01 | 2026-11 | 359 | 3 |
| `hicp_inflation_yoy.PL` | prices | M | percent change on the same month of the previous year | 1997-01 | 2026-11 | 359 | 2 |
| `hicp_non_energy_goods_inflation_yoy.DE` | prices | M | percent change on the same month of the previous year | 1997-01 | 2026-11 | 359 | 2 |
| `hicp_non_energy_goods_inflation_yoy.EA` | prices | M | percent change on the same month of the previous year | 2000-12 | 2026-11 | 312 | 2 |
| `hicp_services_inflation_yoy.DE` | prices | M | percent change on the same month of the previous year | 1997-01 | 2026-11 | 359 | 2 |
| `hicp_services_inflation_yoy.EA` | prices | M | percent change on the same month of the previous year | 2000-12 | 2026-11 | 312 | 2 |
| `household_electricity_price.DE` | prices | S | euro per kWh | 2007-S1 | 2026-S1 | 39 | 0 |
| `household_electricity_price.EA` | prices | S | euro per kWh | 2007-S1 | 2026-S1 | 39 | 0 |
| `household_electricity_price.EU27_2020` | prices | S | euro per kWh | 2007-S1 | 2026-S1 | 39 | 0 |
| `household_electricity_price.FR` | prices | S | euro per kWh | 2007-S2 | 2026-S1 | 38 | 0 |
| `household_electricity_price.IT` | prices | S | euro per kWh | 2008-S1 | 2026-S1 | 37 | 0 |
| `household_gas_price.DE` | prices | S | euro per kWh | 2007-S2 | 2026-S1 | 38 | 0 |
| `household_gas_price.EA` | prices | S | euro per kWh | 2007-S1 | 2026-S1 | 39 | 0 |
| `household_gas_price.EU27_2020` | prices | S | euro per kWh | 2007-S1 | 2026-S1 | 39 | 0 |
| `import_prices_energy_yoy.DE` | prices | M | percent change on the same month of the previous year | 1996-01 | 2026-10 | 370 | 2 |
| `import_prices_yoy.DE` | prices | M | percent change on the same month of the previous year | 1963-01 | 2026-10 | 766 | 2 |
| `industrial_electricity_price.DE` | prices | S | euro per kWh | 2007-S1 | 2026-S1 | 39 | 0 |
| `industrial_electricity_price.EA` | prices | S | euro per kWh | 2007-S1 | 2026-S1 | 39 | 0 |
| `industrial_electricity_price.EU27_2020` | prices | S | euro per kWh | 2007-S1 | 2026-S1 | 39 | 0 |
| `industrial_electricity_price.FR` | prices | S | euro per kWh | 2007-S2 | 2026-S1 | 38 | 0 |
| `industrial_electricity_price.IT` | prices | S | euro per kWh | 2008-S1 | 2026-S1 | 37 | 0 |
| `industrial_gas_price.DE` | prices | S | euro per kWh | 2007-S2 | 2026-S1 | 38 | 0 |
| `industrial_gas_price.EA` | prices | S | euro per kWh | 2007-S1 | 2026-S1 | 39 | 0 |
| `industrial_gas_price.EU27_2020` | prices | S | euro per kWh | 2007-S1 | 2026-S1 | 39 | 0 |
| `producer_prices_energy_yoy.DE` | prices | M | percent change on the same month of the previous year | 2001-01 | 2026-10 | 310 | 2 |
| `producer_prices_index.DE` | prices | M | index, 2021 = 100 | 2000-01 | 2026-10 | 322 | 2 |
| `producer_prices_yoy.DE` | prices | M | percent change on the same month of the previous year | 2001-01 | 2026-10 | 310 | 2 |
| `producer_prices_yoy.EA` | prices | M | percent change on the same month of the previous year | 2001-01 | 2026-10 | 310 | 2 |
| `automotive_production_index.DE` | production and orders | M | index, 2021 = 100 | 1991-01 | 2026-10 | 430 | 2 |
| `basic_metals_production_index.DE` | production and orders | M | index, 2021 = 100 | 1991-01 | 2026-10 | 430 | 2 |
| `capacity_utilization_industry.DE` | production and orders | Q | percent | 1980-Q1 | 2026-Q4 | 188 | 1 |
| `capacity_utilization_industry.EA` | production and orders | Q | percent | 1980-Q1 | 2026-Q4 | 188 | 2 |
| `chemicals_production_index.DE` | production and orders | M | index, 2021 = 100 | 1991-01 | 2026-10 | 430 | 2 |
| `construction_production_index.DE` | production and orders | M | index, 2021 = 100 | 1991-01 | 2026-10 | 430 | 2 |
| `construction_production_index.EA` | production and orders | M | index, 2021 = 100 | 1995-01 | 2026-10 | 382 | 2 |
| `industrial_production_index.DE` | production and orders | M | index, 2021 = 100 | 1991-01 | 2026-10 | 430 | 2 |
| `industrial_production_index.EA` | production and orders | M | index, 2021 = 100 | 1991-01 | 2026-10 | 430 | 2 |
| `industrial_production_index.FR` | production and orders | M | index, 2021 = 100 | 1990-01 | 2026-10 | 442 | 2 |
| `industrial_production_index.IT` | production and orders | M | index, 2021 = 100 | 1990-01 | 2026-10 | 442 | 2 |
| `machinery_production_index.DE` | production and orders | M | index, 2021 = 100 | 1991-01 | 2026-10 | 430 | 2 |
| `manufacturing_new_orders_domestic_index.DE` | production and orders | M | index, 2021 = 100 | 1991-01 | 2026-10 | 430 | 2 |
| `manufacturing_new_orders_ex_large_index.DE` | production and orders | M | index, 2021 = 100 | 2010-01 | 2026-10 | 202 | 2 |
| `manufacturing_new_orders_foreign_index.DE` | production and orders | M | index, 2021 = 100 | 1991-01 | 2026-10 | 430 | 2 |
| `manufacturing_new_orders_index.DE` | production and orders | M | index, 2021 = 100 | 1991-01 | 2026-10 | 430 | 2 |
| `manufacturing_production_index.DE` | production and orders | M | index, 2021 = 100 | 1991-01 | 2026-10 | 430 | 2 |
| `retail_sales_volume_index.DE` | production and orders | M | index, 2021 = 100 | 1994-01 | 2026-10 | 394 | 4 |
| `retail_sales_volume_index.EA` | production and orders | M | index, 2021 = 100 | 2000-01 | 2026-10 | 322 | 2 |
| `government_balance_ratio.DE` | public finances | Q | percent of GDP | 2002-Q1 | 2026-Q2 | 98 | 0 |
| `government_balance_ratio.EA` | public finances | Q | percent of GDP | 2002-Q1 | 2026-Q2 | 98 | 0 |
| `government_debt_ratio.DE` | public finances | Q | percent of GDP | 2000-Q1 | 2026-Q2 | 106 | 0 |
| `government_debt_ratio.EA` | public finances | Q | percent of GDP | 2000-Q1 | 2026-Q2 | 106 | 0 |
| `government_debt_ratio.FR` | public finances | Q | percent of GDP | 2000-Q1 | 2026-Q2 | 106 | 0 |
| `government_debt_ratio.IT` | public finances | Q | percent of GDP | 2000-Q1 | 2026-Q2 | 106 | 0 |
| `construction_confidence.DE` | sentiment and surveys | M | balance of positive and negative answers | 1980-01 | 2026-11 | 563 | 2 |
| `consumer_confidence.DE` | sentiment and surveys | M | balance of positive and negative answers | 1985-01 | 2026-11 | 503 | 2 |
| `consumer_confidence.EA` | sentiment and surveys | M | balance of positive and negative answers | 1985-01 | 2026-11 | 503 | 2 |
| `consumer_price_expectations.DE` | sentiment and surveys | M | balance of positive and negative answers | 1985-01 | 2026-11 | 503 | 2 |
| `consumer_price_expectations.EA` | sentiment and surveys | M | balance of positive and negative answers | 1985-01 | 2026-11 | 503 | 2 |
| `consumer_unemployment_expectations.DE` | sentiment and surveys | M | balance of positive and negative answers | 1985-01 | 2026-11 | 503 | 2 |
| `economic_sentiment_indicator.DE` | sentiment and surveys | M | index, long-term average = 100 | 1980-01 | 2026-11 | 563 | 2 |
| `economic_sentiment_indicator.EA` | sentiment and surveys | M | index, long-term average = 100 | 1980-01 | 2026-11 | 563 | 2 |
| `economic_sentiment_indicator.FR` | sentiment and surveys | M | index, long-term average = 100 | 1985-01 | 2026-11 | 503 | 2 |
| `economic_sentiment_indicator.IT` | sentiment and surveys | M | index, long-term average = 100 | 1980-01 | 2026-11 | 562 | 2 |
| `industry_confidence.DE` | sentiment and surveys | M | balance of positive and negative answers | 1980-01 | 2026-11 | 563 | 2 |
| `industry_confidence.EA` | sentiment and surveys | M | balance of positive and negative answers | 1980-01 | 2026-11 | 563 | 2 |
| `industry_employment_expectations.DE` | sentiment and surveys | M | balance of positive and negative answers | 1982-03 | 2026-11 | 459 | 2 |
| `industry_production_expectations.DE` | sentiment and surveys | M | balance of positive and negative answers | 1980-01 | 2026-11 | 563 | 2 |
| `industry_selling_price_expectations.DE` | sentiment and surveys | M | balance of positive and negative answers | 1980-01 | 2026-11 | 563 | 2 |
| `industry_selling_price_expectations.EA` | sentiment and surveys | M | balance of positive and negative answers | 1980-01 | 2026-11 | 563 | 2 |
| `retail_confidence.DE` | sentiment and surveys | M | balance of positive and negative answers | 1984-02 | 2026-11 | 514 | 2 |
| `services_confidence.DE` | sentiment and surveys | M | balance of positive and negative answers | 1995-04 | 2026-11 | 380 | 2 |
| `services_confidence.EA` | sentiment and surveys | M | balance of positive and negative answers | 1995-04 | 2026-11 | 380 | 2 |
| `construction_limited_by_labour.DE` | shortages | M | percent of firms | 1991-01 | 2026-11 | 431 | 2 |
| `construction_limited_by_material.DE` | shortages | M | percent of firms | 1991-01 | 2026-11 | 431 | 2 |
| `industry_limited_by_demand.DE` | shortages | Q | percent of firms | 1982-Q2 | 2026-Q4 | 179 | 1 |
| `industry_limited_by_financial_constraints.DE` | shortages | Q | percent of firms | 1982-Q2 | 2026-Q4 | 136 | 1 |
| `industry_limited_by_labour.DE` | shortages | Q | percent of firms | 1982-Q2 | 2026-Q4 | 179 | 1 |
| `industry_limited_by_labour.EA` | shortages | Q | percent of firms | 1982-Q3 | 2026-Q4 | 178 | 2 |
| `industry_limited_by_material_equipment.DE` | shortages | Q | percent of firms | 1982-Q2 | 2026-Q4 | 179 | 1 |
| `industry_limited_by_material_equipment.EA` | shortages | Q | percent of firms | 1982-Q3 | 2026-Q4 | 178 | 2 |
| `industry_not_limited.DE` | shortages | Q | percent of firms | 1982-Q2 | 2026-Q4 | 179 | 1 |
| `services_limited_by_labour.DE` | shortages | Q | percent of firms | 2003-Q3 | 2026-Q4 | 94 | 1 |
| `services_limited_by_space_equipment.DE` | shortages | Q | percent of firms | 2003-Q3 | 2026-Q4 | 94 | 1 |
| `goods_exports_value.DE` | trade | M | million euro | 2002-01 | 2026-10 | 298 | 2 |
| `goods_imports_value.DE` | trade | M | million euro | 2002-01 | 2026-10 | 298 | 2 |
| `goods_trade_balance.DE` | trade | M | million euro | 2002-01 | 2026-10 | 298 | 2 |
| `labour_cost_index_yoy.DE` | wages and labour costs | Q | percent change on the same quarter of the previous year | 1997-Q1 | 2026-Q3 | 119 | 1 |
| `labour_cost_index_yoy.EA` | wages and labour costs | Q | percent change on the same quarter of the previous year | 2009-Q1 | 2026-Q3 | 71 | 1 |
| `negotiated_wages_index.DE` | wages and labour costs | M | index, 2020 = 100 | 1991-01 | 2026-09 | 429 | 1 |

</details>

| Topic | Series |
|---|---|
| business demography | 2 |
| commodities | 35 |
| energy | 14 |
| exchange rates | 5 |
| financial stress | 2 |
| high frequency activity | 2 |
| housing | 3 |
| interest rates | 22 |
| labour market | 19 |
| money and credit | 3 |
| output and demand | 24 |
| prices | 46 |
| production and orders | 19 |
| public finances | 6 |
| sentiment and surveys | 19 |
| shortages | 11 |
| trade | 3 |
| wages and labour costs | 3 |

**Companies**

- **Registered companies:** 110 (90 listed, 82 with headquarters in Germany)

**Companies named most often, last 30 days**

| Company | Annotated items |
|---|---|
| Nvidia | 122 |
| Alphabet | 119 |
| Volkswagen | 110 |
| Amazon | 70 |
| Ford | 53 |
| Lufthansa | 46 |
| Apple | 44 |
| Tesla | 37 |
| Mercedes-Benz Group | 37 |
| Deutsche Telekom | 30 |

**Sources**

- **News outlets:** 52 configured (51 active, 1 removed)
- **Press-release sources:** 25 configured (23 active, 2 removed)

<details>
<summary>News outlets: items per source</summary>

| Source | Type | Status | Items | Last 30 days | Annotated | With lead text | Latest publication |
|---|---|---|---|---|---|---|---|
| agrarzeitung | trade press | active | 541 | 235 | 27.4% (148) | 0.0% (0) | 2026-12-29 |
| airliners.de | trade press | active | 962 | 437 | 17.0% (164) | 11.1% (107) | 2026-12-29 |
| Augsburger Allgemeine | regional daily | active | 316 | 118 | 47.5% (150) | 0.0% (0) | 2026-12-29 |
| Automobilwoche | trade press | active | 465 | 192 | 31.2% (145) | 30.8% (143) | 2026-12-29 |
| Berliner Zeitung | regional daily | active | 413 | 189 | 37.5% (155) | 37.5% (155) | 2026-12-29 |
| Bild | tabloid | active | 125 | 66 | 85.6% (107) | 85.6% (107) | 2026-12-28 |
| BR24 | public broadcaster regional | active | 523 | 240 | 32.7% (171) | 0.0% (0) | 2026-12-29 |
| Börsen-Zeitung | business daily | active | 2,100 | 849 | 8.7% (182) | 8.7% (182) | 2026-12-29 |
| Capital | business magazine | active | 398 | 180 | 40.5% (161) | 0.0% (0) | 2026-12-29 |
| CHEManager | trade press | active | 125 | 49 | 81.6% (102) | 81.6% (102) | 2026-12-28 |
| Der Spiegel | weekly magazine | active | 526 | 226 | 30.8% (162) | 0.0% (0) | 2026-12-29 |
| Der Tagesspiegel | national daily | active | 1,197 | 508 | 14.2% (170) | 0.0% (0) | 2026-12-29 |
| Deutsche Handwerks Zeitung | trade press | active | 267 | 109 | 49.4% (132) | 0.0% (0) | 2026-12-29 |
| Deutschlandfunk | public broadcaster national | active | 23 | 10 | 100.0% (23) | 100.0% (23) | 2026-12-22 |
| Die Welt | national daily | active | 4,764 | 2,149 | 3.9% (185) | 3.7% (177) | 2026-12-29 |
| DWDL.de | trade press | active | 565 | 255 | 28.0% (158) | 27.8% (157) | 2026-12-29 |
| ES&T | trade press | active | 120 | 54 | 100.0% (120) | 100.0% (120) | 2026-12-28 |
| FinanzNachrichten.de | financial portal | active | 394 | 177 | 39.3% (155) | 39.3% (155) | 2026-12-29 |
| Focus Online | weekly magazine | active | 942 | 402 | 16.8% (158) | 16.8% (158) | 2026-12-29 |
| Freie Presse | regional daily | active | 209 | 103 | 67.0% (140) | 0.0% (0) | 2026-12-29 |
| Hamburger Abendblatt | regional daily | active | 625 | 256 | 23.8% (149) | 9.0% (56) | 2026-12-29 |
| Handelsblatt | business daily | active | 3,170 | 1,484 | 5.8% (185) | 5.5% (175) | 2026-12-29 |
| hessenschau.de | public broadcaster regional | active | 117 | 50 | 92.3% (108) | 0.0% (0) | 2026-12-28 |
| Immobilien Zeitung | trade press | removed | 0 | 0 | 0.0% (0) | 0.0% (0) | none |
| Kölner Stadt-Anzeiger | regional daily | active | 380 | 235 | 38.2% (145) | 38.2% (145) | 2026-12-29 |
| manager magazin | business magazine | active | 581 | 280 | 28.9% (168) | 0.0% (0) | 2026-12-29 |
| MDR | public broadcaster regional | active | 81 | 31 | 98.8% (80) | 0.0% (0) | 2026-12-29 |
| n-tv.de | online only | active | 586 | 273 | 27.6% (162) | 27.5% (161) | 2026-12-28 |
| Neue Osnabrücker Zeitung | regional daily | active | 541 | 246 | 28.7% (155) | 0.0% (0) | 2026-12-29 |
| onvista | financial portal | active | 740 | 323 | 21.1% (156) | 0.0% (0) | 2026-12-29 |
| Pharmazeutische Zeitung | trade press | active | 552 | 265 | 26.4% (146) | 0.0% (0) | 2026-12-29 |
| pv magazine Deutschland | trade press | active | 200 | 93 | 72.0% (144) | 51.5% (103) | 2026-12-29 |
| rbb24 | public broadcaster regional | active | 139 | 53 | 81.3% (113) | 0.0% (0) | 2026-12-23 |
| Rheinische Post | regional daily | active | 399 | 187 | 39.3% (157) | 0.0% (0) | 2026-12-29 |
| Stern | weekly magazine | active | 407 | 188 | 39.8% (162) | 0.0% (0) | 2026-12-29 |
| Stuttgarter Zeitung | regional daily | active | 924 | 459 | 18.0% (166) | 0.0% (0) | 2026-12-29 |
| Süddeutsche Zeitung | national daily | active | 308 | 144 | 55.8% (172) | 0.0% (0) | 2026-12-28 |
| t-online | online only | active | 239 | 108 | 64.9% (155) | 0.0% (0) | 2026-12-29 |
| t3n | trade press | active | 408 | 188 | 38.0% (155) | 0.0% (0) | 2026-12-29 |
| tagesschau.de | public broadcaster national | active | 477 | 194 | 35.0% (167) | 0.0% (0) | 2026-12-29 |
| taz | national daily | active | 488 | 196 | 33.2% (162) | 0.0% (0) | 2026-12-28 |
| teltarif.de | trade press | active | 418 | 198 | 38.3% (160) | 0.0% (0) | 2026-12-29 |
| Thüringer Allgemeine | regional daily | active | 490 | 195 | 30.8% (151) | 8.8% (43) | 2026-12-29 |
| VDI nachrichten | trade press | active | 91 | 40 | 93.4% (85) | 92.3% (84) | 2026-12-29 |
| Versicherungswirtschaft heute | trade press | active | 337 | 150 | 40.9% (138) | 40.9% (138) | 2026-12-28 |
| wallstreet-online | financial portal | active | 1,688 | 726 | 9.6% (162) | 9.6% (162) | 2026-12-29 |
| WAZ | regional daily | active | 419 | 165 | 36.0% (151) | 9.8% (41) | 2026-12-29 |
| WDR | public broadcaster regional | active | 312 | 137 | 53.5% (167) | 0.0% (0) | 2026-12-28 |
| WEIN+MARKT | trade press | active | 38 | 38 | 60.5% (23) | 15.8% (6) | 2026-12-18 |
| Weser-Kurier | regional daily | active | 394 | 194 | 39.1% (154) | 0.0% (0) | 2026-12-29 |
| WirtschaftsWoche | business magazine | active | 959 | 444 | 18.8% (180) | 18.7% (179) | 2026-12-29 |
| ZDFheute | public broadcaster national | active | 573 | 236 | 29.0% (166) | 23.0% (132) | 2026-12-29 |

</details>

<details>
<summary>Press-release sources: items per source</summary>

| Source | Type | Status | Items | Last 30 days | Annotated | With lead text | Latest publication |
|---|---|---|---|---|---|---|---|
| Alphabet | company | active | 185 | 94 | 100.0% (185) | 100.0% (185) | 2026-12-28 |
| Amazon | company | active | 92 | 44 | 100.0% (92) | 83.7% (77) | 2026-12-23 |
| Apple | company | active | 25 | 14 | 100.0% (25) | 100.0% (25) | 2026-12-17 |
| BMW Group | company | removed | 2 | 0 | 100.0% (2) | 100.0% (2) | 2026-10-25 |
| Bundesanstalt für Finanzdienstleistungsaufsicht | public agency | active | 196 | 74 | 100.0% (196) | 100.0% (196) | 2026-12-23 |
| Bundesvereinigung der Deutschen Arbeitgeberverbände | business association | active | 5 | 5 | 100.0% (5) | 100.0% (5) | 2026-12-15 |
| Continental | company | active | 8 | 3 | 100.0% (8) | 100.0% (8) | 2026-12-17 |
| Deutsche Bundesbank | central bank | active | 153 | 46 | 100.0% (153) | 24.8% (38) | 2026-12-22 |
| Deutsche Telekom | company | active | 47 | 24 | 100.0% (47) | 2.1% (1) | 2026-12-23 |
| Deutscher Gewerkschaftsbund | trade union | active | 80 | 29 | 100.0% (80) | 100.0% (80) | 2026-12-22 |
| Europäische Zentralbank | central bank | active | 57 | 24 | 100.0% (57) | 91.2% (52) | 2026-12-24 |
| Gesamtverband der Deutschen Versicherungswirtschaft | business association | active | 48 | 21 | 100.0% (48) | 100.0% (48) | 2026-12-29 |
| Handelsverband Deutschland | business association | active | 43 | 19 | 100.0% (43) | 100.0% (43) | 2026-12-29 |
| Henkel | company | active | 15 | 4 | 100.0% (15) | 100.0% (15) | 2026-12-16 |
| ifo Institut | research institute | active | 54 | 23 | 100.0% (54) | 100.0% (54) | 2026-12-23 |
| Institut der deutschen Wirtschaft | research institute | removed | 0 | 0 | 0.0% (0) | 0.0% (0) | none |
| Institut für Arbeitsmarkt- und Berufsforschung | research institute | active | 36 | 20 | 100.0% (36) | 100.0% (36) | 2026-12-29 |
| Lufthansa Group | company | active | 25 | 10 | 100.0% (25) | 100.0% (25) | 2026-12-18 |
| Nvidia | company | active | 78 | 32 | 100.0% (78) | 71.8% (56) | 2026-12-14 |
| RWI - Leibniz-Institut für Wirtschaftsforschung | research institute | active | 1 | 0 | 100.0% (1) | 100.0% (1) | 2026-11-09 |
| Sachverständigenrat zur Begutachtung der gesamtwirtschaftlichen Entwicklung | research institute | active | 10 | 1 | 100.0% (10) | 60.0% (6) | 2026-12-03 |
| Statistisches Bundesamt | statistical office | active | 42 | 42 | 100.0% (42) | 0.0% (0) | 2026-12-23 |
| thyssenkrupp | company | active | 6 | 1 | 100.0% (6) | 0.0% (0) | 2026-12-08 |
| Volkswagen Group | company | active | 17 | 7 | 100.0% (17) | 100.0% (17) | 2026-12-17 |
| Wuppertal Institut für Klima, Umwelt, Energie | research institute | active | 46 | 11 | 100.0% (46) | 100.0% (46) | 2026-12-16 |

</details>

**Annotations**

- **Annotated items:** 8,703 of 33,327 (26.1%)
- **Text seen by the model:** title_teaser 22,037, title_only 7,263, lead_text 4,027

**Main topics of economic items, last 30 days** (3,685 items)

| Topic | Items | Share |
|---|---|---|
| Corporate strategy and results | 498 | 13.5% |
| Digital economy and technology | 375 | 10.2% |
| Labour market and wages | 325 | 8.8% |
| Financial markets | 281 | 7.6% |
| Industry and manufacturing | 272 | 7.4% |
| Energy | 237 | 6.4% |
| Consumption and retail | 233 | 6.3% |
| Banking and insurance | 202 | 5.5% |
| Regulation and competition | 195 | 5.3% |
| Growth and business cycle | 190 | 5.2% |

**Fields** (Filled: records with a value that is not null and not empty)

<details>
<summary><code>economic_series</code>: 26 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (1,152) | 238 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (1,152) | 21 |
| `dataset` | Name of the dataset. | 100.0% (1,152) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (1,152) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (1,152) | 1,052 |
| `source_id` | Id of the source (API, file, outlet or press source). | 100.0% (1,152) | 5 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (1,152) | 204 |
| `license` | License or terms of the source. | 100.0% (1,152) | 5 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became public. | 100.0% (1,152) | 2 |
| `series_id` | Id of the series in the catalog. | 100.0% (1,152) | 238 |
| `concept` | What the series measures, independent of the country. | 100.0% (1,152) | 156 |
| `topic` | Topic group of the series. | 100.0% (1,152) | 18 |
| `geo` | Country or area of the series. | 100.0% (1,152) | 10 |
| `frequency` | Frequency of the periods. | 100.0% (1,152) | 5 |
| `unit` | Unit of the values. | 100.0% (1,152) | 39 |
| `provider` | Organization and interface the series is read from. | 100.0% (1,152) | 5 |
| `provider_flow` | Dataset or dataflow of the provider. | 100.0% (1,152) | 43 |
| `provider_key` | Key of the series at the provider. | 100.0% (1,152) | 238 |
| `provider_title` | Title of the series as given by the provider, if the response contains one. | 43.1% (496) | 74 |
| `original_source` | Original compiler of the data if the provider redistributes it, e.g. 'Statistisches Bundesamt' for a Bundesbank series. | 4.8% (55) | 7 |
| `values` | Values by period (YYYY-MM-DD, YYYY-Www, YYYY-MM, YYYY-Qn, YYYY-Sn or YYYY). Revision 0 holds all periods of the series; a later revision only the periods that were added or whose value changed. | 100.0% (1,152) | 16,572 |
| `removed_periods` | Periods whose value disappeared at the provider since the previous revision. | 0.0% (0) | 0 |
| `first_period` | First period of the complete series after this revision. | 100.0% (1,152) | 68 |
| `last_period` | Last period of the complete series after this revision. | 100.0% (1,152) | 73 |
| `observations` | Number of periods of the complete series after this revision. | 100.0% (1,152) | 372 |
| `source_updated` | Last update of the dataset at the provider (UTC), if the provider states it. | 41.8% (481) | 52 |

</details>

<details>
<summary><code>series_catalog</code>: 22 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (238) | 238 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (238) | 1 |
| `dataset` | Name of the dataset. | 100.0% (238) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (238) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (238) | 1 |
| `source_id` | Id of the source (API, file, outlet or press source). | 100.0% (238) | 1 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (238) | 1 |
| `license` | License or terms of the source. | 100.0% (238) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became public. | 100.0% (238) | 1 |
| `series_id` | Stable id of the series: concept and geo, e.g. 'hicp_inflation_yoy.DE'. | 100.0% (238) | 238 |
| `concept` | What the series measures, independent of the country, e.g. 'hicp_inflation_yoy'. | 100.0% (238) | 156 |
| `name` | Name of the series. | 100.0% (238) | 156 |
| `topic` | Topic group of the series. | 100.0% (238) | 18 |
| `geo` | Country or area: Eurostat country code (DE, FR, ...), EA for the euro area (changing composition), EU27_2020, or WLD for world prices. | 100.0% (238) | 10 |
| `frequency` | Frequency of the periods: D daily, W weekly, M monthly, Q quarterly, S half-yearly, A annual. | 100.0% (238) | 5 |
| `unit` | Unit of the values, e.g. 'percent change on the same period of the previous year'. | 100.0% (238) | 39 |
| `provider` | Organization and interface the series is read from. | 100.0% (238) | 5 |
| `provider_flow` | Dataset or dataflow of the provider, e.g. 'prc_hicp_minr' or 'FM'. | 100.0% (238) | 43 |
| `provider_key` | Key of the series at the provider, e.g. an SDMX series key. | 100.0% (238) | 238 |
| `added` | Day on which the series was added to the catalog; start of collection. | 100.0% (238) | 1 |
| `removed` | Day on which the series was removed from the catalog; end of collection. | 0.0% (0) | 0 |
| `removed_reason` | Why the series was removed. | 0.0% (0) | 0 |

</details>

<details>
<summary><code>news_items</code>: 30 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (32,056) | 32,029 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (32,056) | 1 |
| `dataset` | Name of the dataset. | 100.0% (32,056) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (32,056) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (32,056) | 2,416 |
| `source_id` | Id of the source (API, file, outlet or press source). | 100.0% (32,056) | 51 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (32,056) | 32,029 |
| `license` | License or terms of the source. | 100.0% (32,056) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became public. | 100.0% (32,056) | 1 |
| `outlet_id` | Id of the outlet. | 100.0% (32,056) | 51 |
| `outlet_type` | Type of the outlet. | 100.0% (32,056) | 11 |
| `owner_group` | Publisher group of the outlet, or 'public' for public broadcasters. | 100.0% (32,056) | 34 |
| `home_state` | State of a regional outlet; null for national outlets. | 19.6% (6,282) | 10 |
| `outlet_sector` | Sector of a trade press outlet; null for general outlets. | 15.9% (5,089) | 14 |
| `channel` | Where the article was found: RSS/Atom feed or news sitemap. | 100.0% (32,056) | 2 |
| `url` | URL of the article. | 100.0% (32,056) | 32,029 |
| `canonical_url` | Canonical URL declared by the article page. | 10.2% (3,263) | 3,257 |
| `title` | Title of the article. | 100.0% (32,056) | 29,374 |
| `published_at` | Publication time (UTC). | 100.0% (32,050) | 27,097 |
| `updated_at` | Last modification time from the article page (UTC). | 8.4% (2,690) | 2,526 |
| `section` | Section of the outlet, from the page or the feed. | 52.3% (16,755) | 1,205 |
| `feed_categories` | Categories of the item in the feed. | 50.8% (16,278) | 5,268 |
| `keywords` | Keywords from the article page or the news sitemap. | 18.6% (5,972) | 9,136 |
| `jsonld_type` | schema.org type of the article page, e.g. NewsArticle or OpinionNewsArticle. | 8.6% (2,764) | 5 |
| `is_agency_copy` | True if the article is credited to a news agency (dpa, AFP, Reuters, epd, KNA, AP). Null without page data. | 8.6% (2,764) | 2 |
| `author_count` | Number of named authors. Author names are not stored. Null without page data. | 8.6% (2,764) | 8 |
| `word_count` | Word count from the article page. Null if not given. | 1.0% (329) | 296 |
| `is_paywalled` | True if the page marks the article as not accessible for free. Null without page data. | 6.0% (1,930) | 2 |
| `has_video` | True if the article page embeds a video. Null without page data. | 10.6% (3,390) | 2 |
| `content_basis` | Text available for the annotation: title only, title and teaser, or lead text of the page. | 100.0% (32,056) | 3 |

</details>

<details>
<summary><code>press_releases</code>: 19 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (1,271) | 1,265 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (1,271) | 1 |
| `dataset` | Name of the dataset. | 100.0% (1,271) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (1,271) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (1,271) | 916 |
| `source_id` | Id of the source (API, file, outlet or press source). | 100.0% (1,271) | 24 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (1,271) | 1,265 |
| `license` | License or terms of the source. | 100.0% (1,271) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became public. | 100.0% (1,271) | 1 |
| `press_source_id` | Id of the press source. | 100.0% (1,271) | 24 |
| `actor_type` | Type of the issuing actor. | 100.0% (1,271) | 7 |
| `company_id` | Registry id of an issuing company; null for other actors. | 39.3% (500) | 11 |
| `jurisdiction` | Level of the issuer: DE, a state (ISO 3166-2), EU or INT. | 100.0% (1,271) | 3 |
| `url` | URL of the press release. | 100.0% (1,271) | 1,265 |
| `canonical_url` | Canonical URL declared by the page. | 92.6% (1,177) | 1,170 |
| `title` | Title of the press release. | 100.0% (1,271) | 1,219 |
| `published_at` | Publication time (UTC). | 98.7% (1,255) | 980 |
| `feed_categories` | Categories of the item in the feed. | 45.5% (578) | 200 |
| `content_basis` | Text available for the annotation. | 100.0% (1,271) | 3 |

</details>

<details>
<summary><code>text_annotations</code>: 41 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (8,693) | 8,693 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (8,693) | 1 |
| `dataset` | Name of the dataset. | 100.0% (8,693) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (8,693) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (8,693) | 789 |
| `source_id` | Id of the source (API, file, outlet or press source). | 100.0% (8,693) | 75 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (8,693) | 8,683 |
| `license` | License or terms of the source. | 100.0% (8,693) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became public. | 100.0% (8,693) | 1 |
| `item_dataset` | Dataset of the annotated item. | 100.0% (8,693) | 2 |
| `item_id` | record_id of the annotated item. | 100.0% (8,693) | 8,683 |
| `model` | Language model that produced the labels. | 100.0% (8,693) | 3 |
| `extraction_hash` | Hash of the prompt, response schema and model settings. Labels with the same hash were produced under the same conditions. | 100.0% (8,693) | 8 |
| `content_basis` | Text the model saw: title only, title and teaser, or lead text. | 100.0% (8,693) | 3 |
| `is_economic` | Whether the item is about the economy. | 100.0% (8,693) | 2 |
| `topic` | Main economic topic. | 100.0% (8,693) | 20 |
| `topics_secondary` | Further economic topics. | 60.6% (5,269) | 20 |
| `issue_detail` | Specific issue in a few words. | 92.2% (8,011) | 7,426 |
| `article_type` | Form of the item. | 100.0% (8,693) | 8 |
| `sectors` | Sectors the item is mainly about. | 80.6% (7,004) | 26 |
| `mentioned_companies` | Registry ids of the named companies that are in the company registry. | 26.0% (2,257) | 102 |
| `company_roles` | Role of each resolved company, by registry id. | 26.0% (2,257) | 102 |
| `company_tone` | Tone toward each resolved company, by registry id. | 26.0% (2,257) | 102 |
| `other_companies` | Names of further companies that are not in the registry, as returned by the model. | 29.6% (2,575) | 2,292 |
| `institutions` | Institutions that act, decide or comment. | 34.9% (3,031) | 24 |
| `countries` | Countries the item is mainly about (ISO 3166-1 alpha-2). | 77.2% (6,714) | 105 |
| `states_concerned` | German states the item is mainly about. | 20.0% (1,736) | 16 |
| `event_types` | Types of economic events reported. | 67.8% (5,893) | 31 |
| `event_status` | Stage of the main event. | 100.0% (8,693) | 4 |
| `indicators` | Reported indicators with their reported direction. | 23.1% (2,007) | 22 |
| `commodities` | Discussed commodities with the reported direction of their price. | 7.5% (654) | 21 |
| `shortages` | Reported shortages. | 3.2% (279) | 11 |
| `overall_tone` | Overall tone of the item. | 100.0% (8,693) | 4 |
| `economic_outlook` | Expected development as stated in the item. | 100.0% (8,693) | 5 |
| `mentions_uncertainty` | Whether the item refers to economic or economic policy uncertainty. | 100.0% (8,693) | 2 |
| `mentions_recession` | Whether the item refers to a recession. | 100.0% (8,693) | 2 |
| `policy_level` | Main level of economic policy addressed. | 100.0% (8,693) | 6 |
| `government_involved` | Whether a government or its members act or are addressed. | 100.0% (8,693) | 2 |
| `frame` | Dominant news frame (Semetko and Valkenburg). | 100.0% (8,693) | 6 |
| `upcoming_events` | Future events with event_type and date (YYYY-MM-DD). | 5.2% (451) | 274 |
| `communication_type` | Purpose of a press release; 'Not applicable' for news. | 100.0% (8,693) | 13 |

</details>

<details>
<summary><code>companies</code>: 20 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (110) | 110 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (110) | 1 |
| `dataset` | Name of the dataset. | 100.0% (110) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (110) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (110) | 1 |
| `source_id` | Id of the source (API, file, outlet or press source). | 100.0% (110) | 1 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (110) | 1 |
| `license` | License or terms of the source. | 100.0% (110) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became public. | 100.0% (110) | 1 |
| `company_id` | Stable id of the company in the registry, e.g. 'volkswagen'. | 100.0% (110) | 110 |
| `name` | Name of the company or corporate group. | 100.0% (110) | 110 |
| `aliases` | Further names under which the annotation resolves the company, e.g. brands or former names. | 38.2% (42) | 57 |
| `sector` | Main sector of the company. | 100.0% (110) | 24 |
| `country` | Country of the headquarters (ISO 3166-1 alpha-2). | 100.0% (110) | 14 |
| `listed` | Whether the shares of the company are listed on a stock exchange. | 100.0% (110) | 2 |
| `isin` | ISIN of the main share line of a listed company. | 81.8% (90) | 90 |
| `wikidata_qid` | Wikidata id of the company. | 100.0% (110) | 110 |
| `added` | Day on which the company was added to the registry. | 100.0% (110) | 1 |
| `removed` | Day on which the company was removed from the registry. | 0.0% (0) | 0 |
| `removed_reason` | Why the company was removed. | 0.0% (0) | 0 |

</details>

<details>
<summary><code>wikipedia_pageviews</code>: 14 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (1,100) | 1,100 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (1,100) | 1 |
| `dataset` | Name of the dataset. | 100.0% (1,100) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (1,100) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (1,100) | 193 |
| `source_id` | Id of the source (API, file, outlet or press source). | 100.0% (1,100) | 1 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (1,100) | 1,100 |
| `license` | License or terms of the source. | 100.0% (1,100) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became public. | 100.0% (1,100) | 2 |
| `company_id` | Id of the company in the registry. | 100.0% (1,100) | 110 |
| `wikipedia_project` | Wikipedia edition, de.wikipedia. | 100.0% (1,100) | 1 |
| `wikipedia_title` | Title of the article at the time of the request. | 100.0% (1,100) | 110 |
| `wikidata_qid` | Wikidata id from which the article was resolved. | 100.0% (1,100) | 110 |
| `daily_views` | Views by human users per day (UTC), for the days since the previous record. | 100.0% (1,100) | 4,199 |

</details>
<!-- DATASET_OVERVIEW_END -->

## Datasets

| Dataset | Content | Source | Kind |
|---|---|---|---|
| `economic_series` | 238 statistical series: GDP and its components, production and new orders, truck toll mileage and the weekly activity index, HICP and national CPI, producer and import prices, energy prices, wages, labour market, interest rates and yields, money and credit, exchange rates, financial stress, trade, business and consumer surveys, shortages, public finances, house prices, insolvencies, commodity prices and electricity market data | Eurostat, ECB, Bundesbank, World Bank Pink Sheet, SMARD | vintage |
| `series_catalog` | The catalog of the series with concept, unit, frequency, provider and key, recorded when an entry appears or changes | `config/series.toml` | change |
| `companies` | The registry of 110 companies (DAX members, further large German companies, foreign companies) with sector, ISIN and Wikidata id, recorded when an entry appears or changes | `config/companies.toml` | change |
| `wikipedia_pageviews` | Daily views of the German Wikipedia articles of the registered companies, since July 2015 | Wikimedia | day series |
| `news_items` | Metadata of economic news articles of German outlets, business media, financial portals and trade publications | RSS feeds, news sitemaps, article pages | event |
| `press_releases` | Metadata of press releases of central banks, financial supervision, research institutes, associations, unions and companies | RSS feeds | event |
| `text_annotations` | Claude labels of up to 400 news articles and press releases per run (press releases first): topic, sectors, companies with role and tone, institutions, countries, events, reported indicators and commodity prices with their direction, shortages, tone, economic outlook, uncertainty and recession mentions, frame | Claude | event |

**Fields of every record:** `record_id`, `revision`, `dataset`, `schema_version`, `observed_at`, `source_id`, `source_url`, `license`, `backfilled`. All other fields are defined with descriptions in [src/schema.py](src/schema.py); the variables, the sector classification and the prediction targets they serve are described in [project_architecture.md](project_architecture.md).

**Point-in-time correctness.** `observed_at` is the time at which the pipeline observed the item. Filtering `observed_at <= t` gives the state of knowledge at time t, so that models can be tested on past data without information from the future. Records of items that are older than the start of collection (e.g. the history of a series at its first observation) have `backfilled: true`.

**No full texts.** News articles and press releases are stored as titles, URLs, metadata and derived variables. The lead text that Claude reads is not stored.

**Annotated sample.** Every new economic item of a run is stored in `news_items` or `press_releases`. Up to 400 of them are annotated: all press releases, then news items in turns across the outlets, newest first. The other items are stored from the feed data without labels, so that the item counts per outlet stay complete and the annotated sample can be weighted against them.

### Statistical Series and Vintages

Statistical offices revise published values, and models trained on revised data overestimate what was knowable at the time. `economic_series` therefore stores vintages:

- **Revision 0** of a series holds all periods that the provider published at the first observation.
- **Every later revision** holds only the periods that were added or whose value changed, and lists the periods whose value disappeared in `removed_periods`. A run in which nothing changed writes no record.
- `first_period`, `last_period` and `observations` describe the complete series after the revision.

The series as it was known at time t is the result of applying the revisions observed at or before t in the order of `revision`:

```python
import duckdb

revisions = duckdb.sql("""
    select revision, observed_at, "values", removed_periods
    from read_json('data/economic_series/**/*.json', hive_partitioning=true)
    where series_id = 'gdp_real_qoq.DE' and observed_at <= '2027-03-01'
    order by revision
""").fetchall()
vintage = {}
for _, _, values, removed in revisions:
    vintage.update(values)
    for period in removed:
        vintage.pop(period, None)
```

Series ids have the form `<concept>.<geo>`, e.g. `hicp_inflation_yoy.DE` or `hicp_inflation_yoy.EA`. `geo` uses Eurostat country codes, `EA` for the euro area, `EU27_2020`, and `WLD` for world commodity prices. The catalog, the units and the provider keys of all series are in [config/series.toml](config/series.toml) and in the dataset `series_catalog`.

### News Items and Press Releases

| | `news_items` | `press_releases` |
|---|---|---|
| **Author** | A journalistic outlet (`outlet_id`) | An institution, association, union or company (`press_source_id`) |
| **Perspective** | Report about the economy by a third party | Self-presentation of the actor |
| **Sources** | Public broadcasters, national and regional newspapers, magazines, business dailies and magazines, financial portals, trade publications | Bundesbank, ECB, BaFin, German Council of Economic Experts, research institutes, associations, the DGB, corporate newsrooms |
| **Fields that describe the author** | `outlet_type`, `owner_group`, `home_state`, `outlet_sector` | `actor_type`, `company_id`, `jurisdiction` |
| **Stored** | Economic items only: from an economics feed or section, or with an economic term in title, teaser or keywords; all items of business media and trade publications | Every release |
| **Annotation order** | After the press releases, in turns across the outlets | First |
| **Annotation fields used** | All except `communication_type` (`Not applicable`) | All, including `communication_type` (purpose of the release) |

Both are labelled in `text_annotations`; the field `item_dataset` tells which of the two an annotation belongs to. Do not pool the two in an analysis without this distinction, e.g. when counting how often a company is mentioned or with which tone.

**Companies in the annotations.** Claude names the companies of a text; the pipeline resolves the names against [config/companies.toml](config/companies.toml) (name and aliases, with or without legal form). Resolved companies are stored by id in `mentioned_companies` with their role and tone; other company names are stored as written in `other_companies`. The monthly source review lists frequent names that are not in the registry.

## Correlation with Other Datasets

The dataset is built to be correlated with [dataset.politics.germany](https://github.com/kleinnconrad/dataset.politics.germany), [dataset.technology](https://github.com/kleinnconrad/dataset.technology) and later datasets:

- **Time:** all records have `observed_at` and their own dates (periods, `published_at`, `daily_views`); aggregate all datasets to days, ISO weeks or months.
- **Articles:** the `record_id` of a news item is built from the normalized URL in the same way as in dataset.politics.germany, so an article that both pipelines collected has the same `record_id` in both datasets, with its political and its economic labels.
- **Outlets:** outlets that both datasets collect have the same id (e.g. `tagesschau`, `handelsblatt`, `welt`).
- **Entities:** companies, technologies and politicians carry Wikidata ids; countries and states use ISO 3166 codes; sectors map to NACE Rev. 2.

Examples and further keys are described in [project_architecture.md](project_architecture.md#4-correlation-with-other-datasets).

## Data Model

The diagram shows the seven datasets with all their fields, the two reference lists of the sources, and the fields that link them. Each field has a short comment; the full descriptions are in [src/schema.py](src/schema.py).

- **`common_fields`** lists the nine fields that every record of every dataset has. They are not repeated in the dataset entities.
- **`outlet` and `press_source`** are reference lists, not datasets: the outlets and press-release sources in [config/sources.toml](config/sources.toml), with the dates `added` and `removed` of their coverage period.
- **Types:** `list` and `map` are JSON arrays and objects; the comment names their content.

```mermaid
erDiagram
    common_fields {
        string record_id "stable id of the item, e.g. series:hicp_inflation_yoy.DE"
        int revision "0 for the first version, +1 per change"
        string dataset "name of the dataset"
        string schema_version "version of the record schema"
        datetime observed_at "UTC time the pipeline saw this version"
        string source_id "id of the API, file, outlet or press source"
        string source_url "URL of the item or API resource"
        string license "license or terms of the source"
        bool backfilled "older than the start of collection"
    }
    series_catalog {
        string series_id PK "concept.geo, e.g. hicp_inflation_yoy.DE"
        string concept "what the series measures"
        string name "name of the series"
        string topic "topic group, e.g. prices"
        string geo "country or area, e.g. DE, EA, WLD"
        string frequency "D, W, M, Q, S or A"
        string unit "unit of the values"
        string provider "eurostat, ecb, bundesbank, worldbank_cmo, smard"
        string provider_flow "dataset or dataflow of the provider"
        string provider_key "series key at the provider"
        date added "start of collection"
        date removed "end of collection"
        string removed_reason "why the series was removed"
    }
    economic_series {
        string series_id FK "series of the catalog"
        string concept "what the series measures"
        string topic "topic group"
        string geo "country or area"
        string frequency "D, W, M, Q, S or A"
        string unit "unit of the values"
        string provider "organization and interface"
        string provider_flow "dataset or dataflow"
        string provider_key "series key at the provider"
        string provider_title "title at the provider"
        string original_source "original compiler of redistributed data"
        map values "period to value: all at revision 0, changes later"
        list removed_periods "periods that disappeared"
        string first_period "first period of the complete series"
        string last_period "last period of the complete series"
        int observations "periods of the complete series"
        datetime source_updated "last update at the provider"
    }
    companies {
        string company_id PK "registry id, e.g. commerzbank"
        string name "name of the company or group"
        list aliases "further names for the resolution"
        string sector "main sector"
        string country "country of the headquarters"
        bool listed "shares listed on an exchange"
        string isin "ISIN of the main share line"
        string wikidata_qid "Wikidata id"
        date added "start of coverage"
        date removed "end of coverage"
        string removed_reason "why the company was removed"
    }
    wikipedia_pageviews {
        string company_id FK "company of the registry"
        string wikipedia_project "de.wikipedia"
        string wikipedia_title "article title at the request"
        string wikidata_qid "Wikidata id of the company"
        map daily_views "day to views by people"
    }
    outlet {
        string id PK "outlet id, e.g. handelsblatt"
        string name "display name"
        string outlet_type "e.g. business_daily, trade_press"
        string owner_group "publisher group, or public"
        string home_state "state of a regional outlet"
        string sector "sector of a trade publication"
        string paywall_model "free, mixed or hard"
        bool fetch_pages "article pages are fetched"
        date added "start of coverage"
        date removed "end of coverage"
    }
    press_source {
        string id PK "press source id, e.g. bundesbank"
        string name "issuing institution or company"
        string actor_type "e.g. central_bank, company"
        string company_id FK "registry id of a company"
        string jurisdiction "DE, state code, EU or INT"
        date added "start of coverage"
        date removed "end of coverage"
    }
    news_items {
        string outlet_id FK "outlet"
        string outlet_type "type of the outlet"
        string owner_group "publisher group"
        string home_state "state of a regional outlet"
        string outlet_sector "sector of a trade publication"
        string channel "rss or news_sitemap"
        string url "URL of the article"
        string canonical_url "canonical URL of the page"
        string title "title"
        datetime published_at "publication time"
        datetime updated_at "last modification time"
        string section "section of the outlet"
        list feed_categories "categories in the feed"
        list keywords "keywords of the page or sitemap"
        string jsonld_type "schema.org type of the page"
        bool is_agency_copy "credited to a news agency"
        int author_count "number of named authors"
        int word_count "word count of the page"
        bool is_paywalled "not accessible for free"
        bool has_video "page embeds a video"
        string content_basis "title_only, title_teaser or lead_text"
    }
    press_releases {
        string press_source_id FK "press source"
        string actor_type "type of the issuer"
        string company_id FK "issuing company"
        string jurisdiction "DE, state code, EU or INT"
        string url "URL of the release"
        string canonical_url "canonical URL of the page"
        string title "title"
        datetime published_at "publication time"
        list feed_categories "categories in the feed"
        string content_basis "title_only, title_teaser or lead_text"
    }
    text_annotations {
        string item_dataset "news_items or press_releases"
        string item_id FK "record_id of the item"
        string model "Language model"
        string extraction_hash "hash of prompt, schema and settings"
        string content_basis "text the model saw"
        bool is_economic "item is about the economy"
        string topic "main economic topic"
        list topics_secondary "up to two further topics"
        string issue_detail "specific issue in a few words"
        string article_type "news, opinion, interview, ..."
        list sectors "sectors the item is about"
        list mentioned_companies "registry ids of named companies"
        map company_roles "company id to subject, affected, commentator"
        map company_tone "company id to tone"
        list other_companies "names not in the registry"
        list institutions "institutions that act or comment"
        list countries "ISO 3166-1 alpha-2 codes"
        list states_concerned "German states"
        list event_types "economic events reported"
        string event_status "announced, ongoing or concluded"
        map indicators "indicator to reported direction"
        map commodities "commodity to price direction"
        list shortages "shortages reported"
        string overall_tone "positive, neutral, negative, mixed"
        string economic_outlook "improving, stable, deteriorating, ..."
        bool mentions_uncertainty "economic uncertainty mentioned"
        bool mentions_recession "recession mentioned"
        string policy_level "level of economic policy"
        bool government_involved "a government acts or is addressed"
        string frame "dominant news frame"
        list upcoming_events "future events with type and date"
        string communication_type "purpose of a press release"
    }
    series_catalog ||--o{ economic_series : "series_id"
    companies ||--o{ wikipedia_pageviews : "company_id"
    companies ||--o{ press_source : "company_id"
    outlet ||--o{ news_items : "outlet_id"
    press_source ||--o{ press_releases : "press_source_id"
    news_items ||--o| text_annotations : "item_id"
    press_releases ||--o| text_annotations : "item_id"
    companies }o--o{ text_annotations : "mentioned_companies"
```

## Example Records

One record per dataset, taken from test runs of the pipeline on 2026-10-25. The examples are linked:
- **News and annotation:** the Börsen-Zeitung article (`news_items`) has its labels in `text_annotations` (`item_id`).
- **Company:** the labels name company `commerzbank`. It appears in `companies` and in `wikipedia_pageviews` (`company_id`).
- **Series:** the series `hicp_inflation_yoy.DE` appears in `series_catalog` and in `economic_series` (`series_id`).

The values are unchanged from the data files, where each record is one line; here they are formatted for reading. Only `values` of the series example and `daily_views` of the pageviews example are shortened to the last three periods.

<details>
<summary><code>economic_series</code>: the annual HICP inflation rate of Germany at its first observation (values shortened)</summary>

```json
{
  "record_id": "series:hicp_inflation_yoy.DE",
  "revision": 0,
  "dataset": "economic_series",
  "schema_version": "1.0",
  "observed_at": "2026-10-25T14:01:25Z",
  "source_id": "eurostat",
  "source_url": "https://ec.europa.eu/eurostat/api/dissemination/sdmx/2.1/data/prc_hicp_minr/M.RCH_A.TOTAL.DE",
  "license": "Eurostat (reuse authorised with acknowledgement of the source)",
  "backfilled": true,
  "series_id": "hicp_inflation_yoy.DE",
  "concept": "hicp_inflation_yoy",
  "topic": "prices",
  "geo": "DE",
  "frequency": "M",
  "unit": "percent change on the same month of the previous year",
  "provider": "eurostat",
  "provider_flow": "prc_hicp_minr",
  "provider_key": "M.RCH_A.TOTAL.DE",
  "provider_title": null,
  "original_source": null,
  "values": {
    "2026-07": 2.8,
    "2026-08": 2.9,
    "2026-09": 3.3
  },
  "removed_periods": [],
  "first_period": "1997-01",
  "last_period": "2026-09",
  "observations": 357,
  "source_updated": "2026-10-16T23:00:00Z"
}
```

</details>

<details>
<summary><code>series_catalog</code>: the catalog entry of the same series</summary>

```json
{
  "record_id": "series_catalog:hicp_inflation_yoy.DE",
  "revision": 0,
  "dataset": "series_catalog",
  "schema_version": "1.0",
  "observed_at": "2026-10-25T15:19:39Z",
  "source_id": "registry",
  "source_url": "https://github.com/kleinnconrad/dataset.economics.germany/blob/main/config/series.toml",
  "license": "Configuration of this project; no license granted",
  "backfilled": false,
  "series_id": "hicp_inflation_yoy.DE",
  "concept": "hicp_inflation_yoy",
  "name": "Harmonised index of consumer prices (ECOICOP ver. 2), all items, annual rate of change",
  "topic": "prices",
  "geo": "DE",
  "frequency": "M",
  "unit": "percent change on the same month of the previous year",
  "provider": "eurostat",
  "provider_flow": "prc_hicp_minr",
  "provider_key": "M.RCH_A.TOTAL.DE",
  "added": "2026-10-25",
  "removed": null,
  "removed_reason": null
}
```

</details>

<details>
<summary><code>companies</code>: Commerzbank in the company registry</summary>

```json
{
  "record_id": "companies:commerzbank",
  "revision": 0,
  "dataset": "companies",
  "schema_version": "1.0",
  "observed_at": "2026-10-25T15:19:39Z",
  "source_id": "registry",
  "source_url": "https://github.com/kleinnconrad/dataset.economics.germany/blob/main/config/companies.toml",
  "license": "Configuration of this project; no license granted",
  "backfilled": false,
  "company_id": "commerzbank",
  "name": "Commerzbank",
  "aliases": [],
  "sector": "Banking and financial services",
  "country": "DE",
  "listed": true,
  "isin": "DE000CBK1001",
  "wikidata_qid": "Q157617",
  "added": "2026-10-25",
  "removed": null,
  "removed_reason": null
}
```

</details>

<details>
<summary><code>wikipedia_pageviews</code>: the daily views of the Commerzbank article (shortened)</summary>

```json
{
  "record_id": "pageviews:commerzbank:2015-07-01:2026-10-24",
  "revision": 0,
  "dataset": "wikipedia_pageviews",
  "schema_version": "1.0",
  "observed_at": "2026-10-25T14:06:55Z",
  "source_id": "wikimedia_pageviews",
  "source_url": "https://wikimedia.org/api/rest_v1/metrics/pageviews/per-article/de.wikipedia.org/all-access/user/Commerzbank/daily/20150701/20261024",
  "license": "CC0-1.0",
  "backfilled": true,
  "company_id": "commerzbank",
  "wikipedia_project": "de.wikipedia",
  "wikipedia_title": "Commerzbank",
  "wikidata_qid": "Q157617",
  "daily_views": {
    "2026-10-22": 441,
    "2026-10-23": 346,
    "2026-10-24": 246
  }
}
```

</details>

<details>
<summary><code>news_items</code>: a Börsen-Zeitung article on the pressure on France</summary>

```json
{
  "record_id": "news:fffa8de0f12fbe3b",
  "revision": 0,
  "dataset": "news_items",
  "schema_version": "1.0",
  "observed_at": "2026-10-25T15:18:18Z",
  "source_id": "boersen_zeitung",
  "source_url": "https://www.boersen-zeitung.de/news/bz-all-rss/konjunktur-politik/frankreich-von-allen-seiten-unter-druck",
  "license": "Publisher rights; metadata only",
  "backfilled": false,
  "outlet_id": "boersen_zeitung",
  "outlet_type": "business_daily",
  "owner_group": "WM Gruppe",
  "home_state": null,
  "outlet_sector": null,
  "channel": "rss",
  "url": "https://www.boersen-zeitung.de/news/bz-all-rss/konjunktur-politik/frankreich-von-allen-seiten-unter-druck",
  "canonical_url": "https://www.boersen-zeitung.de/konjunktur-politik/frankreich-von-allen-seiten-unter-druck",
  "title": "Frankreich von allen Seiten unter Druck",
  "published_at": "2026-10-25T14:50:56Z",
  "updated_at": "2026-10-25T14:50:57Z",
  "section": "konjunktur-politik",
  "feed_categories": [
    "konjunktur-politik"
  ],
  "keywords": [],
  "jsonld_type": "NewsArticle",
  "is_agency_copy": false,
  "author_count": 3,
  "word_count": null,
  "is_paywalled": true,
  "has_video": false,
  "content_basis": "lead_text"
}
```

</details>

<details>
<summary><code>press_releases</code>: a press release of the Volkswagen Group</summary>

```json
{
  "record_id": "press:f19a9e83e1f219c2",
  "revision": 0,
  "dataset": "press_releases",
  "schema_version": "1.0",
  "observed_at": "2026-10-25T15:05:35Z",
  "source_id": "volkswagen_press",
  "source_url": "https://www.volkswagen-group.com/de/pressemitteilungen/zweites-ueberpruefungsgespraech-volkswagen-ag-und-ig-metall-einigen-sich-auf-den-start-von-verhandlungen-20757",
  "license": "Publisher rights; metadata only",
  "backfilled": false,
  "press_source_id": "volkswagen_press",
  "actor_type": "company",
  "company_id": "volkswagen",
  "jurisdiction": "DE",
  "url": "https://www.volkswagen-group.com/de/pressemitteilungen/zweites-ueberpruefungsgespraech-volkswagen-ag-und-ig-metall-einigen-sich-auf-den-start-von-verhandlungen-20757",
  "canonical_url": "https://www.volkswagen-group.com/de/pressemitteilungen/zweites-ueberpruefungsgespraech-volkswagen-ag-und-ig-metall-einigen-sich-auf-den-start-von-verhandlungen-20757",
  "title": "Zweites Überprüfungsgespräch: Volkswagen AG und IG Metall einigen sich auf den Start von Verhandlungen",
  "published_at": "2026-10-23T00:00:00Z",
  "feed_categories": [],
  "content_basis": "lead_text"
}
```

</details>

<details>
<summary><code>text_annotations</code>: the labels of the Börsen-Zeitung article</summary>

```json
{
  "record_id": "annotation:news:fffa8de0f12fbe3b:5bb86726b9727d69",
  "revision": 0,
  "dataset": "text_annotations",
  "schema_version": "1.0",
  "observed_at": "2026-10-25T15:18:44Z",
  "source_id": "boersen_zeitung",
  "source_url": "https://www.boersen-zeitung.de/news/bz-all-rss/konjunktur-politik/frankreich-von-allen-seiten-unter-druck",
  "license": "Derived data of this project; no license granted",
  "backfilled": false,
  "item_dataset": "news_items",
  "item_id": "news:fffa8de0f12fbe3b",
  "model": "gemini-2.5-flash",
  "extraction_hash": "5bb86726b9727d69",
  "content_basis": "lead_text",
  "is_economic": true,
  "topic": "Public finances and taxes",
  "topics_secondary": [
    "Monetary policy and interest rates",
    "Growth and business cycle"
  ],
  "issue_detail": "Frankreich unter Druck",
  "article_type": "News",
  "sectors": [],
  "mentioned_companies": [
    "commerzbank"
  ],
  "company_roles": {
    "commerzbank": "Commentator"
  },
  "company_tone": {
    "commerzbank": "Neutral"
  },
  "other_companies": [],
  "institutions": [
    "European Central Bank",
    "Other"
  ],
  "countries": [
    "FR"
  ],
  "states_concerned": [],
  "event_types": [
    "Budget decision"
  ],
  "event_status": "Ongoing",
  "indicators": {
    "Interest rates": "Rising"
  },
  "commodities": {},
  "shortages": [],
  "overall_tone": "Negative",
  "economic_outlook": "Deteriorating",
  "mentions_uncertainty": false,
  "mentions_recession": false,
  "policy_level": "European Union",
  "government_involved": true,
  "frame": "Economic consequences",
  "upcoming_events": [],
  "communication_type": "Not applicable"
}
```

</details>

## Sources and Fetch Rules

- **APIs and data files:** Eurostat, ECB and Bundesbank (SDMX 2.1 REST, SDMX-CSV), the World Bank Pink Sheet (xlsx), SMARD (JSON), the Wikimedia Pageviews API and the Wikidata API. These documented interfaces are used under their terms, without keys.
- **Websites:** the news outlets and press-release sources in [config/sources.toml](config/sources.toml), read through RSS/Atom feeds, news sitemaps and, where permitted, the article pages; the commodity markets page of the World Bank, which links the current Pink Sheet.
- **robots.txt:** every website request is checked against the robots.txt of its host for the user agent `GermanEconomicsDataset`, with the longest-match rule of RFC 9309. A crawl delay is honored; a host that requires more than 120 seconds is not fetched.
- **Bot protection:** a source that answers with HTTP 401/403, a challenge page or a CAPTCHA is set to `blocked` and is not fetched again until it is reset by hand. The pipeline does not use a headless browser.
- **Text and data mining reservations:** a source whose host or pages declare a machine-readable reservation (TDMRep header, `/.well-known/tdmrep.json` or meta tag) is set to `tdm_reserved` and is not used. For outlets whose robots.txt states a reservation under § 44b UrhG in plain text, article pages are not fetched (`fetch_pages = false`); their feed items are used with title and teaser only.
- **Pacing:** at most one request per second per host, retries for server errors and rate limits.
- **Source review:** on the first day of every month, `source_review.yml` checks the list and proposes removals, fixes and additions as a pull request (see [Workflows](#workflows)).

## Pipeline

```mermaid
sequenceDiagram
    participant Action as GitHub Actions
    participant Run as main.py / pipeline.py
    participant Web as Feeds and pages
    participant Claude as Claude API
    participant Stats as Eurostat / ECB / Bundesbank
    participant Files as Pink Sheet / SMARD
    participant Wiki as Wikimedia / Wikidata
    participant Store as storage.py / state.py

    Action->>Run: Pipeline run (Tuesdays and Fridays, 02:07 Europe/Berlin)
    Run->>Store: New and changed entries of the series catalog and the company registry
    Run->>Web: Feeds and news sitemaps of all due sources
    loop Up to 400 new items (press releases first), in turns across the sources
        Run->>Web: Article page (metadata, lead text), where permitted
        Run->>Claude: One message batch with 10 items per request
        Claude-->>Run: Labels per item, company names resolved against the registry
        Run->>Store: Items and annotations (every 100 items)
    end
    Run->>Store: Further new items without labels
    Run->>Stats: Every catalog series (SDMX-CSV)
    Run->>Store: New and revised vintages
    Run->>Files: SMARD daily data; Pink Sheet if it changed (once a week)
    Run->>Wiki: Daily views of the company articles since the last stored day (once a week)
    Action->>Action: Update the README overview, commit data/
```

The feeds run right after the registries, because news items leave the feeds after a few days; the statistical series can also be fetched by a later run, because their providers keep the history. `commodities` and `wikipedia_pageviews` run once a week, six days or more after their last complete run.

**Run deadline.** The collectors start no new work 25 minutes after the start of the run (`RUN_DEADLINE_MINUTES`), so that the workflow commits the data before its timeout of 130 minutes. The time spent waiting for the message batch of the annotation (at most 60 minutes, and 10 to cancel it) is added to the deadline, and the labels of prepared items may be requested for 10 more minutes. A collector that stops at the deadline has the status `partial` and continues in the next run; a collector that has not started by then is skipped. Items of the feeds that are not annotated by the deadline are stored without labels. The statistical collectors also have a time budget of about twice their usual duration (`ecb` 5 minutes, `bundesbank` 2, `eurostat` 6, `electricity` 2; none in `backfill` runs), so that a slow provider does not take the time of the collectors after it. A collector that reaches its budget stops in the same way; the next run starts with the series that were left over.

Each collector runs in isolation: a failure is logged in `data/state/collectors.json` and the run log, the other collectors continue, and the data already written is kept. The run then ends with exit code 1, so that the workflow fails visibly.

## Data Files

| Path | Content |
|---|---|
| `data/<dataset>/year=YYYY/month=MM/<dataset>_YYYY-MM-DD.json` | Records of a dataset observed on one UTC day |
| `data/state/seen/<dataset>.json` | Items already written, with content hash and revision |
| `data/state/seen/economic_series/<series_id>.json` | Current values of a series, compared with the next download |
| `data/state/collectors.json` | First run, last run, failures and cursor per collector |
| `data/state/sources.json` | Health status of the news and press-release sources |
| `data/state/run_log.jsonl` | One line per run with the outcome and counters of each collector |

Each data file is a JSON list with one record per line. The folder names `year=` and `month=` let DuckDB, Polars and pyarrow read a dataset as one table:

```python
import duckdb
news = duckdb.sql("select * from read_json('data/news_items/**/*.json', hive_partitioning=true)").df()
```

## Workflows

| Workflow | Schedule | Purpose |
|---|---|---|
| `pipeline.yml` | Tuesdays and Fridays, 02:07 Europe/Berlin | Runs the due collectors (timeout 130 minutes), updates the overview and commits `data/` and `README.md` |
| `notify.yml` | After each `normal` or `backfill` run of `pipeline.yml` | Posts a summary of the run (status and records per collector, new and revised series, annotated items, Claude tokens and estimated cost) as a commit comment that mentions the repository owner |
| `source_review.yml` | First day of every month, 07:17 Europe/Berlin | Checks the sources and proposes changes of `config/sources.toml` as a pull request; reports unregistered companies and stale series |
| `ci.yml` | Pull requests, pushes to `main` | Lint, tests and commit message checks |

**Notification email.** GitHub sends an email for the mention in the comment of `notify.yml` if email notifications for participating and @mentions are enabled (the default, under **Settings > Notifications** of the GitHub account). The summary is built by `scripts/run_summary.py` from the last line of `data/state/run_log.jsonl`; the cost estimate uses the list prices in that script.

**Source review.** `source_review.yml` (code in [src/source_review.py](src/source_review.py)) proposes changes of `config/sources.toml` as a pull request from the branch `source-review`; they take effect when the pull request is merged. The description lists every change with its reason.
- **Removals:** sources that are `blocked` or `tdm_reserved`, that are `broken` and still fail, that have no working feed left, whose robots.txt requires a crawl delay above 120 seconds, or that yielded no economic item in 90 days. A removed source keeps its entry with `removed` and `removed_reason`. To keep a source with low yield, set `keep = true` in its entry.
- **Fixes:** feeds that return HTTP 404 or 410, are disallowed by robots.txt or whose newest item is older than 180 days are removed; feeds that moved permanently get their new URL. Page fetching is turned off where robots.txt states a TDM reservation in natural language or requires a crawl delay above 10 seconds.
- **Additions:** Claude with web search looks for the official press-release feeds of the federal economic institutions, of business associations, research institutes and trade unions, of the newsrooms of registered companies without a press source (the most frequently named first) and of trade publications for sectors without one. Each candidate is checked with the fetch rules of the pipeline: readable robots.txt, no TDM reservation, no bot protection, and recent items. At most five sources are added per review, with `added` set to the review date.
- **Exclusions:** rejected candidates are added to the `[[excluded]]` entries with their attributes, so that the search does not propose them again. Blocked, TDM-reserved, duplicate and irrelevant candidates stay excluded until the entry is changed by hand; every review checks the others again.
- **Registries:** the description lists company names of the annotations of the last 90 days that are not in `config/companies.toml`, and catalog series whose newest period is older than expected for their frequency. Add a company with its verified Wikidata id, or update a series in `config/series.toml` and record the change in the measurement log of [project_architecture.md](project_architecture.md#11-measurement-log).

The review sends about four Claude requests with web search per month, which cost an estimated 1 to 2 US dollars (up to eight web searches of 0.01 US dollars per request, and the tokens). A pull request opened with the `GITHUB_TOKEN` starts no workflows, so the review starts `ci.yml` on its branch. The next review rebuilds the branch, so merge or close the pull request before the first day of the next month.

**Manual runs.** The workflows can be started by hand: open the **Actions** tab, select **German Economics Pipeline** (or **Source Review**, **CI**), click **Run workflow**, and choose the branch and the inputs. The modes of `pipeline.yml`:
- `normal`: same as the scheduled run; commits the data.
- `backfill`: imports the history of all collectors except the feeds, without the weekly intervals, and commits it (timeout 90 minutes).
- `shadow`: runs on a copy of the state in a temporary folder and uploads the output as an artifact; nothing is committed.
- `dry-run`: runs the collectors without writing any data; the feeds collector reads the feeds and sitemaps only (no article pages, no Claude calls).

The input `collectors` restricts a manual run to a comma-separated list of collectors, e.g. `feeds`; selected collectors run even if they are not due.

## Configuration

| Variable | Default | Purpose |
|---|---|---|
| `ANTHROPIC_API_KEY` | none | Key of the Claude API (required for the annotation of news and press releases and for the search of the source review) |
| `CLAUDE_MODEL` | `claude-sonnet-5-6` | Model for the annotation and the search of the source review; stored in every annotation record |
| `MAX_CLAUDE_CALLS_PER_RUN` | 50 | Claude requests per run, including the answers of the message batch and retries |
| `MAX_ANNOTATIONS_PER_RUN` | 400 | News articles and press releases annotated per run; further new items are stored without labels |
| `CLAUDE_BATCH_WAIT_MINUTES` | 60 | Minutes to wait for the answers of the Message Batches API; the open requests are then canceled and sent as normal requests |
| `CLAUDE_CONCURRENCY` | 4 | Normal Claude requests sent at the same time |
| `NEWS_LOOKBACK_HOURS` | 96 | Age limit of new feed and sitemap items |
| `NEWS_FETCH_PAGES` | on | Fetch article pages for metadata and lead text |
| `RUN_DEADLINE_MINUTES` | 25 | Minutes after the start after which the collectors start no new work (85 in `backfill` runs) |
| `COLLECTORS` | all due | Comma-separated list of collectors to run; listed collectors run even if they are not due |

The statistical series, companies and sources are configured in [config/series.toml](config/series.toml), [config/companies.toml](config/companies.toml) and [config/sources.toml](config/sources.toml). Fixed thresholds, such as the source status rules, are constants in the modules that use them.

## Running Locally

```bash
uv sync
uv run python src/main.py --dry-run --collectors feeds              # read the feeds only
uv run python src/main.py --collectors ecb,bundesbank,eurostat       # statistical series
uv run python src/main.py --backfill                                 # import the history (no feeds)
uv run python src/main.py --max-annotations 20                       # a short full run
uv run python src/generate_dataset_overview.py                       # README overview
uv run python src/source_review.py --report review.md --no-search    # source review; changes config/sources.toml
```

Secrets are read from a `.env` file in the repository root (`ANTHROPIC_API_KEY=...`); the file is listed in `.gitignore`. Local runs write to `~/Downloads/german_economics_dataset/` unless `--output-dir` is given; in GitHub Actions they write to `data/`. The collectors, in the order of a run, are `series_catalog`, `companies`, `feeds`, `ecb`, `bundesbank`, `eurostat`, `electricity`, `commodities` and `wikipedia_pageviews`.

## Continuous Integration

The `CI` workflow runs on every pull request and on pushes to `main`:

| Job | Checks |
|---|---|
| `Lint` | `uv.lock` matches `pyproject.toml`; `ruff check`; `actionlint` (including `shellcheck`) on the workflow files |
| `Tests` | The tests in `tests/` on Python 3.11 and 3.14. They run offline, with a fake web and a fake Claude client, and check that every module imports, that the configuration files are valid and that the README matches the schema. |
| `Conventional Commits` | Every commit of a pull request follows the Conventional Commits format (pull requests only) |
| `CI passed` | Succeeds only if all jobs above succeeded or were skipped; use it as the required status check of `main` |

Dependencies are managed with [uv](https://docs.astral.sh/uv/): `pyproject.toml` declares them, `uv.lock` pins them, and Dependabot proposes weekly updates. Run the checks locally before pushing:

```bash
uv lock --check
uv run ruff check .
uv run pytest
```

## Setup

1. Add the repository secret `ANTHROPIC_API_KEY` under **Settings > Secrets and variables > Actions**.
2. Under **Settings > Actions > General > Workflow permissions**, choose read and write permissions, so that the workflows can push, and allow GitHub Actions to create and approve pull requests, so that the source review can open its pull request.
3. Start `pipeline.yml` once by hand in the mode `backfill`. It imports the history of all series (from 1949 for the national CPI, from 1960 for commodity prices, from 2015 for electricity data and pageviews) and takes about 10 minutes. Without the backfill, the first scheduled run imports the same history.

## Sources and Attribution

No license is granted for the code or the data of this repository. The data contains material of third parties, which remains subject to the terms of its sources; the field `license` of every record names them:

| Source | Datasets | Terms and required attribution |
|---|---|---|
| Eurostat (https://ec.europa.eu/eurostat) | `economic_series` | Reuse authorised with acknowledgement of the source: "Source: Eurostat". The business and consumer surveys are conducted by the European Commission (DG ECFIN). |
| European Central Bank, ECB Data Portal (https://data.ecb.europa.eu) | `economic_series` | Reuse free of charge with acknowledgement of the source: "Source: ECB". |
| Deutsche Bundesbank, time series database (https://www.bundesbank.de) | `economic_series` | Reuse with attribution: "Source: Deutsche Bundesbank"; redistributed series name their original compiler (Statistisches Bundesamt, Bundesagentur für Arbeit) in `original_source`. |
| World Bank Commodity Price Data, Pink Sheet (https://www.worldbank.org/en/research/commodity-markets) | `economic_series` | CC BY 4.0: "Source: World Bank". |
| Bundesnetzagentur, SMARD (https://www.smard.de) | `economic_series` | CC BY 4.0: "Bundesnetzagentur \| SMARD.de". |
| Wikimedia Foundation, Pageviews API; Wikidata | `wikipedia_pageviews`, Wikidata ids of `companies` | CC0 1.0 |
| News outlets and press-release issuers listed in `config/sources.toml` | `news_items`, `press_releases` | Rights of the publishers. Only titles, URLs, metadata and derived variables are stored; the texts are not stored. |

The labels in `text_annotations` were produced by this project with Claude, and until 2026-12-27 with Google Gemini.
