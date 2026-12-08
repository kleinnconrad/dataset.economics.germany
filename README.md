# German Economics Dataset
[![CI](https://github.com/kleinnconrad/dataset.economics.germany/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/kleinnconrad/dataset.economics.germany/actions/workflows/ci.yml)

A dataset of the German economy for economic analysis and prediction. A pipeline in GitHub Actions runs twice a week (Tuesdays and Fridays) for at most 30 minutes. It collects statistical series (GDP, prices and inflation, interest rates, commodity prices, electricity, labour market, production, surveys including shortages), the public attention to large companies, and the economic news of German outlets and the press releases of economic institutions and companies. It labels the news and press releases with Google Gemini (`gemini-3.5-flash-lite`) and stores everything as partitioned JSON files in this repository. Statistical series are stored as vintages, so that every past state of a revised series can be reconstructed.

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
**Last updated:** 2026-12-08 12:14 UTC

| Dataset | Records | Items | Files | Observed | Content |
|---|---|---|---|---|---|
| `economic_series` | 891 | 238 | 14 | 2026-10-25 to 2026-12-08 | A vintage of a statistical series: all values at the first observation, then the added, revised and removed periods. |
| `series_catalog` | 238 | 238 | 1 | 2026-10-25 to 2026-10-25 | An entry of the series catalog, recorded when it appears or changes. |
| `news_items` | 22,695 | 22,680 | 14 | 2026-10-25 to 2026-12-08 | Metadata of one news article. The text is not stored. |
| `press_releases` | 939 | 934 | 14 | 2026-10-25 to 2026-12-08 | Metadata of one press release. The text is not stored. |
| `text_annotations` | 5,896 | 5,896 | 14 | 2026-10-25 to 2026-12-08 | Gemini labels of one news article or press release. |
| `companies` | 110 | 110 | 1 | 2026-10-25 to 2026-10-25 | An entry of the company registry, recorded when it appears or changes. |
| `wikipedia_pageviews` | 660 | 660 | 6 | 2026-10-25 to 2026-12-01 | Daily views of the German Wikipedia article of a registered company. |

**Runs**

- **Latest run:** 2026-12-08 11:49 UTC (normal)
  - `bundesbank`: ok (economic_series 9)
  - `commodities`: skipped; run deadline of 25 minutes reached before the collector started
  - `companies`: ok
  - `ecb`: ok (economic_series 10)
  - `electricity`: skipped; run deadline of 25 minutes reached before the collector started
  - `eurostat`: partial (economic_series 5)
  - `feeds`: ok (news_items 1,528, press_releases 57, text_annotations 399)
  - `series_catalog`: ok
  - `wikipedia_pageviews`: skipped; run deadline of 25 minutes reached before the collector started

**Statistical series**

- **Active series:** 238 (eurostat 143, worldbank_cmo 35, ecb 27, bundesbank 19, smard 14); with stored values: 238

<details>
<summary>Series: latest period and number of revisions</summary>

| Series | Topic | Frequency | Unit | First period | Latest period | Periods | Revisions |
|---|---|---|---|---|---|---|---|
| `bankruptcy_declarations_index.DE` | business demography | M | index, 2021 = 100 | 2015-01 | 2026-08 | 140 | 2 |
| `business_registrations_index.DE` | business demography | M | index, 2021 = 100 | 2015-01 | 2026-09 | 141 | 2 |
| `aluminium_price.WLD` | commodities | M | US dollar per metric ton | 1960-01 | 2026-10 | 802 | 1 |
| `brent_crude_oil_price.WLD` | commodities | M | US dollar per barrel | 1960-01 | 2026-10 | 802 | 1 |
| `coal_australia_price.WLD` | commodities | M | US dollar per metric ton | 1970-01 | 2026-10 | 682 | 1 |
| `cocoa_price.WLD` | commodities | M | US dollar per kilogram | 1960-01 | 2026-10 | 802 | 1 |
| `coffee_arabica_price.WLD` | commodities | M | US dollar per kilogram | 1960-01 | 2026-10 | 802 | 1 |
| `commodity_price_index_agriculture.WLD` | commodities | M | index, 2010 = 100 (nominal US dollars) | 1960-01 | 2026-10 | 802 | 1 |
| `commodity_price_index_base_metals.WLD` | commodities | M | index, 2010 = 100 (nominal US dollars) | 1960-01 | 2026-10 | 802 | 1 |
| `commodity_price_index_energy.WLD` | commodities | M | index, 2010 = 100 (nominal US dollars) | 1960-01 | 2026-10 | 802 | 1 |
| `commodity_price_index_fertilizers.WLD` | commodities | M | index, 2010 = 100 (nominal US dollars) | 1960-01 | 2026-10 | 802 | 1 |
| `commodity_price_index_food.WLD` | commodities | M | index, 2010 = 100 (nominal US dollars) | 1960-01 | 2026-10 | 802 | 1 |
| `commodity_price_index_metals_minerals.WLD` | commodities | M | index, 2010 = 100 (nominal US dollars) | 1960-01 | 2026-10 | 802 | 1 |
| `commodity_price_index_non_energy.WLD` | commodities | M | index, 2010 = 100 (nominal US dollars) | 1960-01 | 2026-10 | 802 | 1 |
| `commodity_price_index_precious_metals.WLD` | commodities | M | index, 2010 = 100 (nominal US dollars) | 1960-01 | 2026-10 | 802 | 1 |
| `commodity_price_index_total.WLD` | commodities | M | index, 2010 = 100 (nominal US dollars) | 1960-01 | 2026-10 | 802 | 1 |
| `copper_price.WLD` | commodities | M | US dollar per metric ton | 1960-01 | 2026-10 | 802 | 1 |
| `cotton_price.WLD` | commodities | M | US dollar per kilogram | 1960-01 | 2026-10 | 802 | 1 |
| `crude_oil_average_price.WLD` | commodities | M | US dollar per barrel | 1960-01 | 2026-10 | 802 | 1 |
| `dap_fertilizer_price.WLD` | commodities | M | US dollar per metric ton | 1967-01 | 2026-10 | 718 | 1 |
| `gold_price.WLD` | commodities | M | US dollar per troy ounce | 1960-01 | 2026-10 | 802 | 1 |
| `iron_ore_price.WLD` | commodities | M | US dollar per dry metric ton unit | 1960-01 | 2026-10 | 802 | 1 |
| `lead_price.WLD` | commodities | M | US dollar per metric ton | 1960-01 | 2026-10 | 802 | 1 |
| `maize_price.WLD` | commodities | M | US dollar per metric ton | 1960-01 | 2026-10 | 802 | 1 |
| `natural_gas_europe_price.WLD` | commodities | M | US dollar per million British thermal units | 1960-01 | 2026-10 | 802 | 1 |
| `natural_gas_us_price.WLD` | commodities | M | US dollar per million British thermal units | 1960-01 | 2026-10 | 802 | 1 |
| `nickel_price.WLD` | commodities | M | US dollar per metric ton | 1960-01 | 2026-10 | 802 | 1 |
| `palm_oil_price.WLD` | commodities | M | US dollar per metric ton | 1960-01 | 2026-10 | 802 | 1 |
| `platinum_price.WLD` | commodities | M | US dollar per troy ounce | 1960-01 | 2026-10 | 802 | 1 |
| `potassium_chloride_price.WLD` | commodities | M | US dollar per metric ton | 1960-01 | 2026-10 | 802 | 1 |
| `silver_price.WLD` | commodities | M | US dollar per troy ounce | 1960-01 | 2026-10 | 802 | 1 |
| `soybeans_price.WLD` | commodities | M | US dollar per metric ton | 1960-01 | 2026-10 | 802 | 1 |
| `sugar_world_price.WLD` | commodities | M | US dollar per kilogram | 1960-01 | 2026-10 | 802 | 1 |
| `tin_price.WLD` | commodities | M | US dollar per metric ton | 1960-01 | 2026-10 | 802 | 1 |
| `urea_price.WLD` | commodities | M | US dollar per metric ton | 1960-01 | 2026-10 | 802 | 1 |
| `wheat_price.WLD` | commodities | M | US dollar per metric ton | 1960-01 | 2026-10 | 802 | 1 |
| `zinc_price.WLD` | commodities | M | US dollar per metric ton | 1960-01 | 2026-10 | 802 | 1 |
| `day_ahead_power_price.DE` | energy | D | euro per MWh | 2018-10-01 | 2026-12-03 | 2,985 | 12 |
| `grid_load.DE` | energy | D | MWh per day | 2015-01-01 | 2026-12-03 | 4,355 | 12 |
| `power_generation_biomass.DE` | energy | D | MWh per day | 2015-01-01 | 2026-12-03 | 4,355 | 12 |
| `power_generation_hard_coal.DE` | energy | D | MWh per day | 2015-01-01 | 2026-12-03 | 4,355 | 12 |
| `power_generation_hydro.DE` | energy | D | MWh per day | 2015-01-01 | 2026-12-03 | 4,355 | 12 |
| `power_generation_lignite.DE` | energy | D | MWh per day | 2015-01-01 | 2026-12-03 | 4,355 | 12 |
| `power_generation_natural_gas.DE` | energy | D | MWh per day | 2015-01-01 | 2026-12-03 | 4,355 | 12 |
| `power_generation_other_conventional.DE` | energy | D | MWh per day | 2015-01-01 | 2026-12-03 | 4,355 | 12 |
| `power_generation_other_renewable.DE` | energy | D | MWh per day | 2015-01-01 | 2026-12-03 | 4,354 | 12 |
| `power_generation_pumped_storage.DE` | energy | D | MWh per day | 2015-01-01 | 2026-12-03 | 4,351 | 12 |
| `power_generation_solar.DE` | energy | D | MWh per day | 2015-01-01 | 2026-12-03 | 4,355 | 12 |
| `power_generation_wind_offshore.DE` | energy | D | MWh per day | 2015-01-01 | 2026-12-03 | 4,355 | 12 |
| `power_generation_wind_onshore.DE` | energy | D | MWh per day | 2015-01-01 | 2026-12-03 | 4,355 | 12 |
| `residual_load.DE` | energy | D | MWh per day | 2015-01-01 | 2026-12-03 | 4,355 | 12 |
| `eur_chf.EA` | exchange rates | D | Swiss franc per euro | 1999-01-04 | 2026-12-07 | 7,152 | 13 |
| `eur_cny.EA` | exchange rates | D | yuan renminbi per euro | 2000-01-13 | 2026-12-07 | 6,885 | 13 |
| `eur_gbp.EA` | exchange rates | D | pound sterling per euro | 1999-01-04 | 2026-12-07 | 7,152 | 13 |
| `eur_jpy.EA` | exchange rates | D | yen per euro | 1999-01-04 | 2026-12-07 | 7,152 | 13 |
| `eur_usd.EA` | exchange rates | D | US dollar per euro | 1999-01-04 | 2026-12-07 | 7,152 | 13 |
| `systemic_stress_index.DE` | financial stress | D | index (0 to 1) | 1980-01-04 | 2026-12-04 | 12,243 | 13 |
| `systemic_stress_index.EA` | financial stress | D | index (0 to 1) | 1980-01-03 | 2026-12-04 | 12,250 | 13 |
| `truck_toll_mileage_index.DE` | high frequency activity | D | index, 2021 = 100 | 2008-01-01 | 2026-11-28 | 6,907 | 6 |
| `weekly_activity_index.DE` | high frequency activity | W | percent | 2004-W27 | 2026-W49 | 1,171 | 7 |
| `house_price_index.DE` | housing | Q | index, 2015 = 100 | 2005-Q1 | 2026-Q2 | 86 | 0 |
| `house_prices_yoy.DE` | housing | Q | percent change on the same quarter of the previous year | 2006-Q1 | 2026-Q2 | 82 | 0 |
| `house_prices_yoy.EA` | housing | Q | percent change on the same quarter of the previous year | 2006-Q1 | 2026-Q2 | 82 | 0 |
| `bund_yield_10y.DE` | interest rates | D | percent per annum | 1997-08-07 | 2026-12-07 | 7,447 | 13 |
| `bund_yield_2y.DE` | interest rates | D | percent per annum | 1997-08-07 | 2026-12-07 | 7,447 | 13 |
| `bund_yield_30y.DE` | interest rates | D | percent per annum | 2000-08-01 | 2026-12-07 | 6,695 | 13 |
| `bund_yield_5y.DE` | interest rates | D | percent per annum | 1997-08-07 | 2026-12-07 | 7,447 | 13 |
| `corporate_loan_rate_new_business.DE` | interest rates | M | percent per annum | 2000-01 | 2026-10 | 322 | 2 |
| `corporate_loan_rate_new_business.EA` | interest rates | M | percent per annum | 2000-01 | 2026-10 | 322 | 2 |
| `ecb_deposit_facility_rate.EA` | interest rates | D | percent per annum | 1999-01-01 | 2026-09-16 | 69 | 0 |
| `ecb_main_refinancing_rate.EA` | interest rates | D | percent per annum | 1999-01-01 | 2026-09-16 | 48 | 0 |
| `ecb_marginal_lending_rate.EA` | interest rates | D | percent per annum | 1999-01-01 | 2026-09-16 | 69 | 0 |
| `euribor_12m.EA` | interest rates | M | percent per annum | 1994-01 | 2026-11 | 395 | 2 |
| `euribor_3m.EA` | interest rates | M | percent per annum | 1994-01 | 2026-11 | 395 | 2 |
| `euro_area_aaa_yield_10y.EA` | interest rates | D | percent per annum | 2004-09-06 | 2026-12-07 | 5,690 | 13 |
| `euro_area_aaa_yield_2y.EA` | interest rates | D | percent per annum | 2004-09-06 | 2026-12-07 | 5,690 | 13 |
| `euro_short_term_rate.EA` | interest rates | D | percent per annum | 2019-10-01 | 2026-12-07 | 1,841 | 13 |
| `expected_real_rate_10y.DE` | interest rates | M | percent per annum | 1989-10 | 2026-11 | 446 | 1 |
| `long_term_interest_rate.DE` | interest rates | M | percent per annum | 1990-01 | 2026-10 | 442 | 1 |
| `long_term_interest_rate.ES` | interest rates | M | percent per annum | 1991-11 | 2026-10 | 420 | 2 |
| `long_term_interest_rate.FR` | interest rates | M | percent per annum | 1986-01 | 2026-10 | 490 | 1 |
| `long_term_interest_rate.IT` | interest rates | M | percent per annum | 1991-03 | 2026-10 | 428 | 1 |
| `long_term_interest_rate.NL` | interest rates | M | percent per annum | 1986-04 | 2026-10 | 487 | 1 |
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
| `unemployment_rate.NL` | labour market | M | percent of the labour force | 1983-01 | 2026-10 | 526 | 1 |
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
| `gdp_real_qoq.ES` | output and demand | Q | percent change on the previous quarter | 1995-Q2 | 2026-Q3 | 126 | 1 |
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
| `hicp_energy_inflation_yoy.EA` | prices | M | percent change on the same month of the previous year | 1997-01 | 2026-11 | 359 | 3 |
| `hicp_food_inflation_yoy.DE` | prices | M | percent change on the same month of the previous year | 1997-01 | 2026-11 | 359 | 2 |
| `hicp_food_inflation_yoy.EA` | prices | M | percent change on the same month of the previous year | 1997-01 | 2026-11 | 359 | 3 |
| `hicp_index.DE` | prices | M | index, 2025 = 100 | 1996-01 | 2026-11 | 371 | 3 |
| `hicp_index.EA` | prices | M | index, 2025 = 100 | 1996-01 | 2026-11 | 371 | 3 |
| `hicp_inflation_mom.DE` | prices | M | percent change on the previous month | 1996-02 | 2026-11 | 370 | 2 |
| `hicp_inflation_mom.EA` | prices | M | percent change on the previous month | 1996-02 | 2026-11 | 370 | 3 |
| `hicp_inflation_yoy.AT` | prices | M | percent change on the same month of the previous year | 1997-01 | 2026-11 | 359 | 2 |
| `hicp_inflation_yoy.DE` | prices | M | percent change on the same month of the previous year | 1997-01 | 2026-11 | 359 | 3 |
| `hicp_inflation_yoy.EA` | prices | M | percent change on the same month of the previous year | 1997-01 | 2026-11 | 359 | 2 |
| `hicp_inflation_yoy.ES` | prices | M | percent change on the same month of the previous year | 1997-01 | 2026-11 | 359 | 2 |
| `hicp_inflation_yoy.FR` | prices | M | percent change on the same month of the previous year | 1997-01 | 2026-11 | 359 | 3 |
| `hicp_inflation_yoy.IT` | prices | M | percent change on the same month of the previous year | 1997-01 | 2026-11 | 359 | 2 |
| `hicp_inflation_yoy.NL` | prices | M | percent change on the same month of the previous year | 1997-01 | 2026-11 | 359 | 2 |
| `hicp_inflation_yoy.PL` | prices | M | percent change on the same month of the previous year | 1997-01 | 2026-10 | 358 | 1 |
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
| `automotive_production_index.DE` | production and orders | M | index, 2021 = 100 | 1991-01 | 2026-09 | 429 | 1 |
| `basic_metals_production_index.DE` | production and orders | M | index, 2021 = 100 | 1991-01 | 2026-09 | 429 | 1 |
| `capacity_utilization_industry.DE` | production and orders | Q | percent | 1980-Q1 | 2026-Q4 | 188 | 1 |
| `capacity_utilization_industry.EA` | production and orders | Q | percent | 1980-Q1 | 2026-Q4 | 188 | 2 |
| `chemicals_production_index.DE` | production and orders | M | index, 2021 = 100 | 1991-01 | 2026-09 | 429 | 1 |
| `construction_production_index.DE` | production and orders | M | index, 2021 = 100 | 1991-01 | 2026-09 | 429 | 1 |
| `construction_production_index.EA` | production and orders | M | index, 2021 = 100 | 1995-01 | 2026-09 | 381 | 1 |
| `industrial_production_index.DE` | production and orders | M | index, 2021 = 100 | 1991-01 | 2026-09 | 429 | 1 |
| `industrial_production_index.EA` | production and orders | M | index, 2021 = 100 | 1991-01 | 2026-09 | 429 | 1 |
| `industrial_production_index.FR` | production and orders | M | index, 2021 = 100 | 1990-01 | 2026-10 | 442 | 2 |
| `industrial_production_index.IT` | production and orders | M | index, 2021 = 100 | 1990-01 | 2026-09 | 441 | 1 |
| `machinery_production_index.DE` | production and orders | M | index, 2021 = 100 | 1991-01 | 2026-09 | 429 | 1 |
| `manufacturing_new_orders_domestic_index.DE` | production and orders | M | index, 2021 = 100 | 1991-01 | 2026-10 | 430 | 2 |
| `manufacturing_new_orders_ex_large_index.DE` | production and orders | M | index, 2021 = 100 | 2010-01 | 2026-10 | 202 | 2 |
| `manufacturing_new_orders_foreign_index.DE` | production and orders | M | index, 2021 = 100 | 1991-01 | 2026-10 | 430 | 2 |
| `manufacturing_new_orders_index.DE` | production and orders | M | index, 2021 = 100 | 1991-01 | 2026-10 | 430 | 2 |
| `manufacturing_production_index.DE` | production and orders | M | index, 2021 = 100 | 1991-01 | 2026-09 | 429 | 1 |
| `retail_sales_volume_index.DE` | production and orders | M | index, 2021 = 100 | 1994-01 | 2026-10 | 394 | 3 |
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
| `goods_exports_value.DE` | trade | M | million euro | 2002-01 | 2026-09 | 297 | 1 |
| `goods_imports_value.DE` | trade | M | million euro | 2002-01 | 2026-09 | 297 | 1 |
| `goods_trade_balance.DE` | trade | M | million euro | 2002-01 | 2026-09 | 297 | 1 |
| `labour_cost_index_yoy.DE` | wages and labour costs | Q | percent change on the same quarter of the previous year | 1997-Q1 | 2026-Q2 | 118 | 0 |
| `labour_cost_index_yoy.EA` | wages and labour costs | Q | percent change on the same quarter of the previous year | 2009-Q1 | 2026-Q2 | 70 | 0 |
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
| Nvidia | 297 |
| Alphabet | 120 |
| Volkswagen | 95 |
| Amazon | 90 |
| Lufthansa | 69 |
| Ford | 48 |
| Mercedes-Benz Group | 47 |
| Microsoft | 38 |
| Deutsche Bank | 38 |
| Apple | 32 |

**Sources**

- **News outlets:** 52 configured (51 active, 1 removed)
- **Press-release sources:** 25 configured (23 active, 2 removed)

<details>
<summary>News outlets: items per source</summary>

| Source | Type | Status | Items | Last 30 days | Annotated | With lead text | Latest publication |
|---|---|---|---|---|---|---|---|
| agrarzeitung | trade press | active | 391 | 256 | 25.3% (99) | 0.0% (0) | 2026-12-08 |
| airliners.de | trade press | active | 672 | 437 | 15.3% (103) | 6.8% (46) | 2026-12-08 |
| Augsburger Allgemeine | regional daily | active | 239 | 155 | 43.9% (105) | 0.0% (0) | 2026-12-08 |
| Automobilwoche | trade press | active | 347 | 233 | 30.0% (104) | 29.4% (102) | 2026-12-08 |
| Berliner Zeitung | regional daily | active | 287 | 197 | 36.2% (104) | 36.2% (104) | 2026-12-08 |
| Bild | tabloid | active | 85 | 58 | 82.4% (70) | 82.4% (70) | 2026-12-08 |
| BR24 | public broadcaster regional | active | 380 | 315 | 29.2% (111) | 0.0% (0) | 2026-12-08 |
| Börsen-Zeitung | business daily | active | 1,551 | 1,017 | 7.3% (113) | 7.3% (113) | 2026-12-08 |
| Capital | business magazine | active | 278 | 180 | 39.2% (109) | 0.0% (0) | 2026-12-08 |
| CHEManager | trade press | active | 91 | 65 | 83.5% (76) | 83.5% (76) | 2026-12-08 |
| Der Spiegel | weekly magazine | active | 371 | 245 | 29.1% (108) | 0.0% (0) | 2026-12-08 |
| Der Tagesspiegel | national daily | active | 872 | 589 | 13.0% (113) | 0.0% (0) | 2026-12-08 |
| Deutsche Handwerks Zeitung | trade press | active | 198 | 132 | 50.5% (100) | 0.0% (0) | 2026-12-08 |
| Deutschlandfunk | public broadcaster national | active | 16 | 10 | 100.0% (16) | 100.0% (16) | 2026-12-06 |
| Die Welt | national daily | active | 3,338 | 2,269 | 3.4% (114) | 3.3% (110) | 2026-12-08 |
| DWDL.de | trade press | active | 370 | 238 | 25.1% (93) | 25.1% (93) | 2026-12-04 |
| ES&T | trade press | active | 84 | 54 | 100.0% (84) | 100.0% (84) | 2026-12-08 |
| FinanzNachrichten.de | financial portal | active | 277 | 177 | 37.5% (104) | 37.5% (104) | 2026-12-08 |
| Focus Online | weekly magazine | active | 702 | 479 | 15.2% (107) | 15.2% (107) | 2026-12-08 |
| Freie Presse | regional daily | active | 127 | 78 | 74.8% (95) | 0.0% (0) | 2026-12-08 |
| Hamburger Abendblatt | regional daily | active | 465 | 307 | 21.7% (101) | 9.5% (44) | 2026-12-08 |
| Handelsblatt | business daily | active | 2,204 | 1,501 | 5.2% (114) | 4.9% (108) | 2026-12-08 |
| hessenschau.de | public broadcaster regional | active | 84 | 59 | 91.7% (77) | 0.0% (0) | 2026-12-07 |
| Immobilien Zeitung | trade press | removed | 0 | 0 | 0.0% (0) | 0.0% (0) | none |
| Kölner Stadt-Anzeiger | regional daily | active | 215 | 159 | 47.0% (101) | 47.0% (101) | 2026-12-08 |
| manager magazin | business magazine | active | 395 | 262 | 28.1% (111) | 0.0% (0) | 2026-12-08 |
| MDR | public broadcaster regional | active | 62 | 39 | 98.4% (61) | 0.0% (0) | 2026-12-08 |
| n-tv.de | online only | active | 403 | 270 | 26.3% (106) | 26.1% (105) | 2026-12-08 |
| Neue Osnabrücker Zeitung | regional daily | active | 375 | 241 | 27.7% (104) | 0.0% (0) | 2026-12-08 |
| onvista | financial portal | active | 548 | 363 | 19.2% (105) | 0.0% (0) | 2026-12-08 |
| Pharmazeutische Zeitung | trade press | active | 377 | 270 | 24.4% (92) | 0.0% (0) | 2026-12-08 |
| pv magazine Deutschland | trade press | active | 137 | 90 | 71.5% (98) | 41.6% (57) | 2026-12-08 |
| rbb24 | public broadcaster regional | active | 110 | 82 | 77.3% (85) | 0.0% (0) | 2026-12-08 |
| Rheinische Post | regional daily | active | 272 | 180 | 38.2% (104) | 0.0% (0) | 2026-12-08 |
| Stern | weekly magazine | active | 279 | 179 | 38.4% (107) | 0.0% (0) | 2026-12-08 |
| Stuttgarter Zeitung | regional daily | active | 625 | 438 | 16.8% (105) | 0.0% (0) | 2026-12-08 |
| Süddeutsche Zeitung | national daily | active | 209 | 135 | 54.1% (113) | 0.0% (0) | 2026-12-08 |
| t-online | online only | active | 167 | 111 | 62.3% (104) | 0.0% (0) | 2026-12-08 |
| t3n | trade press | active | 279 | 179 | 36.9% (103) | 0.0% (0) | 2026-12-08 |
| tagesschau.de | public broadcaster national | active | 357 | 251 | 31.9% (114) | 0.0% (0) | 2026-12-08 |
| taz | national daily | active | 363 | 251 | 30.6% (111) | 0.0% (0) | 2026-12-08 |
| teltarif.de | trade press | active | 280 | 180 | 35.4% (99) | 0.0% (0) | 2026-12-08 |
| Thüringer Allgemeine | regional daily | active | 365 | 242 | 28.2% (103) | 7.4% (27) | 2026-12-08 |
| VDI nachrichten | trade press | active | 65 | 41 | 93.8% (61) | 92.3% (60) | 2026-12-08 |
| Versicherungswirtschaft heute | trade press | active | 246 | 166 | 41.1% (101) | 41.1% (101) | 2026-12-08 |
| wallstreet-online | financial portal | active | 1,242 | 830 | 8.4% (104) | 8.4% (104) | 2026-12-08 |
| WAZ | regional daily | active | 315 | 213 | 33.0% (104) | 7.3% (23) | 2026-12-08 |
| WDR | public broadcaster regional | active | 229 | 154 | 49.8% (114) | 0.0% (0) | 2026-12-08 |
| WEIN+MARKT | trade press | active | 13 | 13 | 46.2% (6) | 30.8% (4) | 2026-12-03 |
| Weser-Kurier | regional daily | active | 261 | 166 | 37.9% (99) | 0.0% (0) | 2026-12-08 |
| WirtschaftsWoche | business magazine | active | 658 | 439 | 16.9% (111) | 16.9% (111) | 2026-12-08 |
| ZDFheute | public broadcaster national | active | 419 | 290 | 27.2% (114) | 22.4% (94) | 2026-12-08 |

</details>

<details>
<summary>Press-release sources: items per source</summary>

| Source | Type | Status | Items | Last 30 days | Annotated | With lead text | Latest publication |
|---|---|---|---|---|---|---|---|
| Alphabet | company | active | 119 | 99 | 100.0% (119) | 100.0% (119) | 2026-12-07 |
| Amazon | company | active | 72 | 56 | 100.0% (72) | 84.7% (61) | 2026-12-08 |
| Apple | company | active | 16 | 14 | 100.0% (16) | 100.0% (16) | 2026-12-03 |
| BMW Group | company | removed | 2 | 0 | 100.0% (2) | 100.0% (2) | 2026-10-25 |
| Bundesanstalt für Finanzdienstleistungsaufsicht | public agency | active | 136 | 93 | 100.0% (136) | 100.0% (136) | 2026-12-08 |
| Bundesvereinigung der Deutschen Arbeitgeberverbände | business association | active | 1 | 1 | 100.0% (1) | 100.0% (1) | 2026-12-04 |
| Continental | company | active | 6 | 3 | 100.0% (6) | 100.0% (6) | 2026-12-08 |
| Deutsche Bundesbank | central bank | active | 131 | 90 | 100.0% (131) | 22.9% (30) | 2026-12-08 |
| Deutsche Telekom | company | active | 32 | 21 | 100.0% (32) | 3.1% (1) | 2026-12-08 |
| Deutscher Gewerkschaftsbund | trade union | active | 63 | 39 | 100.0% (63) | 100.0% (63) | 2026-12-08 |
| Europäische Zentralbank | central bank | active | 45 | 29 | 100.0% (45) | 91.1% (41) | 2026-12-08 |
| Gesamtverband der Deutschen Versicherungswirtschaft | business association | active | 36 | 25 | 100.0% (36) | 100.0% (36) | 2026-12-08 |
| Handelsverband Deutschland | business association | active | 29 | 19 | 100.0% (29) | 100.0% (29) | 2026-12-07 |
| Henkel | company | active | 13 | 7 | 100.0% (13) | 100.0% (13) | 2026-12-02 |
| ifo Institut | research institute | active | 43 | 27 | 100.0% (43) | 100.0% (43) | 2026-12-08 |
| Institut der deutschen Wirtschaft | research institute | removed | 0 | 0 | 0.0% (0) | 0.0% (0) | none |
| Institut für Arbeitsmarkt- und Berufsforschung | research institute | active | 24 | 19 | 100.0% (24) | 100.0% (24) | 2026-12-08 |
| Lufthansa Group | company | active | 18 | 12 | 100.0% (18) | 100.0% (18) | 2026-12-07 |
| Nvidia | company | active | 76 | 69 | 100.0% (76) | 71.1% (54) | 2026-12-07 |
| RWI - Leibniz-Institut für Wirtschaftsforschung | research institute | active | 1 | 1 | 100.0% (1) | 100.0% (1) | 2026-11-09 |
| Sachverständigenrat zur Begutachtung der gesamtwirtschaftlichen Entwicklung | research institute | active | 10 | 9 | 100.0% (10) | 60.0% (6) | 2026-12-03 |
| Statistisches Bundesamt | statistical office | active | 11 | 11 | 100.0% (11) | 0.0% (0) | 2026-12-08 |
| thyssenkrupp | company | active | 6 | 3 | 100.0% (6) | 0.0% (0) | 2026-12-08 |
| Volkswagen Group | company | active | 11 | 6 | 100.0% (11) | 100.0% (11) | 2026-11-30 |
| Wuppertal Institut für Klima, Umwelt, Energie | research institute | active | 38 | 32 | 100.0% (38) | 100.0% (38) | 2026-12-07 |

</details>

**Annotations**

- **Annotated items:** 5,899 of 23,634 (25.0%)
- **Text seen by the model:** title_teaser 15,783, title_only 5,138, lead_text 2,713

**Main topics of economic items, last 30 days** (3,681 items)

| Topic | Items | Share |
|---|---|---|
| Corporate strategy and results | 530 | 14.4% |
| Labour market and wages | 416 | 11.3% |
| Digital economy and technology | 411 | 11.2% |
| Financial markets | 298 | 8.1% |
| Industry and manufacturing | 266 | 7.2% |
| Public finances and taxes | 236 | 6.4% |
| Banking and insurance | 234 | 6.4% |
| Consumption and retail | 194 | 5.3% |
| Regulation and competition | 191 | 5.2% |
| Energy | 183 | 5.0% |

**Fields** (Filled: records with a value that is not null and not empty)

<details>
<summary><code>economic_series</code>: 26 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (891) | 238 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (891) | 14 |
| `dataset` | Name of the dataset. | 100.0% (891) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (891) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (891) | 825 |
| `source_id` | Id of the source (API, file, outlet or press source). | 100.0% (891) | 5 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (891) | 204 |
| `license` | License or terms of the source. | 100.0% (891) | 5 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became public. | 100.0% (891) | 2 |
| `series_id` | Id of the series in the catalog. | 100.0% (891) | 238 |
| `concept` | What the series measures, independent of the country. | 100.0% (891) | 156 |
| `topic` | Topic group of the series. | 100.0% (891) | 18 |
| `geo` | Country or area of the series. | 100.0% (891) | 10 |
| `frequency` | Frequency of the periods. | 100.0% (891) | 5 |
| `unit` | Unit of the values. | 100.0% (891) | 39 |
| `provider` | Organization and interface the series is read from. | 100.0% (891) | 5 |
| `provider_flow` | Dataset or dataflow of the provider. | 100.0% (891) | 43 |
| `provider_key` | Key of the series at the provider. | 100.0% (891) | 238 |
| `provider_title` | Title of the series as given by the provider, if the response contains one. | 40.4% (360) | 74 |
| `original_source` | Original compiler of the data if the provider redistributes it, e.g. 'Statistisches Bundesamt' for a Bundesbank series. | 5.5% (49) | 7 |
| `values` | Values by period (YYYY-MM-DD, YYYY-Www, YYYY-MM, YYYY-Qn, YYYY-Sn or YYYY). Revision 0 holds all periods of the series; a later revision only the periods that were added or whose value changed. | 100.0% (891) | 16,545 |
| `removed_periods` | Periods whose value disappeared at the provider since the previous revision. | 0.0% (0) | 0 |
| `first_period` | First period of the complete series after this revision. | 100.0% (891) | 68 |
| `last_period` | Last period of the complete series after this revision. | 100.0% (891) | 53 |
| `observations` | Number of periods of the complete series after this revision. | 100.0% (891) | 287 |
| `source_updated` | Last update of the dataset at the provider (UTC), if the provider states it. | 47.0% (419) | 44 |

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
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (22,695) | 22,680 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (22,695) | 1 |
| `dataset` | Name of the dataset. | 100.0% (22,695) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (22,695) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (22,695) | 1,599 |
| `source_id` | Id of the source (API, file, outlet or press source). | 100.0% (22,695) | 51 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (22,695) | 22,680 |
| `license` | License or terms of the source. | 100.0% (22,695) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became public. | 100.0% (22,695) | 1 |
| `outlet_id` | Id of the outlet. | 100.0% (22,695) | 51 |
| `outlet_type` | Type of the outlet. | 100.0% (22,695) | 11 |
| `owner_group` | Publisher group of the outlet, or 'public' for public broadcasters. | 100.0% (22,695) | 34 |
| `home_state` | State of a regional outlet; null for national outlets. | 19.4% (4,411) | 10 |
| `outlet_sector` | Sector of a trade press outlet; null for general outlets. | 15.6% (3,550) | 14 |
| `channel` | Where the article was found: RSS/Atom feed or news sitemap. | 100.0% (22,695) | 2 |
| `url` | URL of the article. | 100.0% (22,695) | 22,680 |
| `canonical_url` | Canonical URL declared by the article page. | 9.4% (2,126) | 2,121 |
| `title` | Title of the article. | 100.0% (22,695) | 21,017 |
| `published_at` | Publication time (UTC). | 100.0% (22,692) | 19,204 |
| `updated_at` | Last modification time from the article page (UTC). | 7.8% (1,764) | 1,642 |
| `section` | Section of the outlet, from the page or the feed. | 52.2% (11,849) | 983 |
| `feed_categories` | Categories of the item in the feed. | 50.9% (11,544) | 4,206 |
| `keywords` | Keywords from the article page or the news sitemap. | 18.2% (4,139) | 6,941 |
| `jsonld_type` | schema.org type of the article page, e.g. NewsArticle or OpinionNewsArticle. | 7.9% (1,804) | 5 |
| `is_agency_copy` | True if the article is credited to a news agency (dpa, AFP, Reuters, epd, KNA, AP). Null without page data. | 7.9% (1,804) | 2 |
| `author_count` | Number of named authors. Author names are not stored. Null without page data. | 7.9% (1,804) | 7 |
| `word_count` | Word count from the article page. Null if not given. | 1.0% (219) | 201 |
| `is_paywalled` | True if the page marks the article as not accessible for free. Null without page data. | 5.4% (1,231) | 2 |
| `has_video` | True if the article page embeds a video. Null without page data. | 9.7% (2,210) | 2 |
| `content_basis` | Text available for the annotation: title only, title and teaser, or lead text of the page. | 100.0% (22,695) | 3 |

</details>

<details>
<summary><code>press_releases</code>: 19 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (939) | 934 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (939) | 1 |
| `dataset` | Name of the dataset. | 100.0% (939) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (939) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (939) | 679 |
| `source_id` | Id of the source (API, file, outlet or press source). | 100.0% (939) | 24 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (939) | 934 |
| `license` | License or terms of the source. | 100.0% (939) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became public. | 100.0% (939) | 1 |
| `press_source_id` | Id of the press source. | 100.0% (939) | 24 |
| `actor_type` | Type of the issuing actor. | 100.0% (939) | 7 |
| `company_id` | Registry id of an issuing company; null for other actors. | 39.5% (371) | 11 |
| `jurisdiction` | Level of the issuer: DE, a state (ISO 3166-2), EU or INT. | 100.0% (939) | 3 |
| `url` | URL of the press release. | 100.0% (939) | 934 |
| `canonical_url` | Canonical URL declared by the page. | 94.9% (891) | 885 |
| `title` | Title of the press release. | 100.0% (939) | 897 |
| `published_at` | Publication time (UTC). | 98.3% (923) | 741 |
| `feed_categories` | Categories of the item in the feed. | 45.6% (428) | 119 |
| `content_basis` | Text available for the annotation. | 100.0% (939) | 3 |

</details>

<details>
<summary><code>text_annotations</code>: 41 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (5,896) | 5,896 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (5,896) | 1 |
| `dataset` | Name of the dataset. | 100.0% (5,896) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (5,896) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (5,896) | 559 |
| `source_id` | Id of the source (API, file, outlet or press source). | 100.0% (5,896) | 75 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (5,896) | 5,889 |
| `license` | License or terms of the source. | 100.0% (5,896) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became public. | 100.0% (5,896) | 1 |
| `item_dataset` | Dataset of the annotated item. | 100.0% (5,896) | 2 |
| `item_id` | record_id of the annotated item. | 100.0% (5,896) | 5,889 |
| `model` | Gemini model that produced the labels. | 100.0% (5,896) | 2 |
| `extraction_hash` | Hash of the prompt, response schema and model settings. Labels with the same hash were produced under the same conditions. | 100.0% (5,896) | 5 |
| `content_basis` | Text the model saw: title only, title and teaser, or lead text. | 100.0% (5,896) | 3 |
| `is_economic` | Whether the item is about the economy. | 100.0% (5,896) | 2 |
| `topic` | Main economic topic. | 100.0% (5,896) | 20 |
| `topics_secondary` | Further economic topics. | 60.4% (3,564) | 20 |
| `issue_detail` | Specific issue in a few words. | 92.6% (5,457) | 5,047 |
| `article_type` | Form of the item. | 100.0% (5,896) | 8 |
| `sectors` | Sectors the item is mainly about. | 80.5% (4,749) | 26 |
| `mentioned_companies` | Registry ids of the named companies that are in the company registry. | 27.8% (1,641) | 96 |
| `company_roles` | Role of each resolved company, by registry id. | 27.8% (1,641) | 96 |
| `company_tone` | Tone toward each resolved company, by registry id. | 27.8% (1,641) | 96 |
| `other_companies` | Names of further companies that are not in the registry, as returned by the model. | 30.3% (1,785) | 1,701 |
| `institutions` | Institutions that act, decide or comment. | 33.4% (1,971) | 24 |
| `countries` | Countries the item is mainly about (ISO 3166-1 alpha-2). | 74.8% (4,410) | 96 |
| `states_concerned` | German states the item is mainly about. | 19.0% (1,119) | 16 |
| `event_types` | Types of economic events reported. | 68.5% (4,040) | 31 |
| `event_status` | Stage of the main event. | 100.0% (5,896) | 4 |
| `indicators` | Reported indicators with their reported direction. | 23.5% (1,385) | 22 |
| `commodities` | Discussed commodities with the reported direction of their price. | 6.8% (401) | 19 |
| `shortages` | Reported shortages. | 3.2% (187) | 11 |
| `overall_tone` | Overall tone of the item. | 100.0% (5,896) | 4 |
| `economic_outlook` | Expected development as stated in the item. | 100.0% (5,896) | 5 |
| `mentions_uncertainty` | Whether the item refers to economic or economic policy uncertainty. | 100.0% (5,896) | 2 |
| `mentions_recession` | Whether the item refers to a recession. | 100.0% (5,896) | 2 |
| `policy_level` | Main level of economic policy addressed. | 100.0% (5,896) | 6 |
| `government_involved` | Whether a government or its members act or are addressed. | 100.0% (5,896) | 2 |
| `frame` | Dominant news frame (Semetko and Valkenburg). | 100.0% (5,896) | 6 |
| `upcoming_events` | Future events with event_type and date (YYYY-MM-DD). | 4.7% (277) | 176 |
| `communication_type` | Purpose of a press release; 'Not applicable' for news. | 100.0% (5,896) | 13 |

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
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (660) | 660 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (660) | 1 |
| `dataset` | Name of the dataset. | 100.0% (660) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (660) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (660) | 124 |
| `source_id` | Id of the source (API, file, outlet or press source). | 100.0% (660) | 1 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (660) | 660 |
| `license` | License or terms of the source. | 100.0% (660) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became public. | 100.0% (660) | 2 |
| `company_id` | Id of the company in the registry. | 100.0% (660) | 110 |
| `wikipedia_project` | Wikipedia edition, de.wikipedia. | 100.0% (660) | 1 |
| `wikipedia_title` | Title of the article at the time of the request. | 100.0% (660) | 110 |
| `wikidata_qid` | Wikidata id from which the article was resolved. | 100.0% (660) | 110 |
| `daily_views` | Views by human users per day (UTC), for the days since the previous record. | 100.0% (660) | 4,171 |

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
| `text_annotations` | Gemini labels of up to 400 news articles and press releases per run (press releases first): topic, sectors, companies with role and tone, institutions, countries, events, reported indicators and commodity prices with their direction, shortages, tone, economic outlook, uncertainty and recession mentions, frame | Gemini | event |

**Fields of every record:** `record_id`, `revision`, `dataset`, `schema_version`, `observed_at`, `source_id`, `source_url`, `license`, `backfilled`. All other fields are defined with descriptions in [src/schema.py](src/schema.py); the variables, the sector classification and the prediction targets they serve are described in [project_architecture.md](project_architecture.md).

**Point-in-time correctness.** `observed_at` is the time at which the pipeline observed the item. Filtering `observed_at <= t` gives the state of knowledge at time t, so that models can be tested on past data without information from the future. Records of items that are older than the start of collection (e.g. the history of a series at its first observation) have `backfilled: true`.

**No full texts.** News articles and press releases are stored as titles, URLs, metadata and derived variables. The lead text that Gemini reads is not stored.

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

**Companies in the annotations.** Gemini names the companies of a text; the pipeline resolves the names against [config/companies.toml](config/companies.toml) (name and aliases, with or without legal form). Resolved companies are stored by id in `mentioned_companies` with their role and tone; other company names are stored as written in `other_companies`. The monthly source review lists frequent names that are not in the registry.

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
        string model "Gemini model"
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
- **News and annotation:** the Börsen-Zeitung article (`news_items`) has its Gemini labels in `text_annotations` (`item_id`).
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
<summary><code>text_annotations</code>: the Gemini labels of the Börsen-Zeitung article</summary>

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
    participant Gemini as Gemini API
    participant Stats as Eurostat / ECB / Bundesbank
    participant Files as Pink Sheet / SMARD
    participant Wiki as Wikimedia / Wikidata
    participant Store as storage.py / state.py

    Action->>Run: Pipeline run (Tuesdays and Fridays, 02:07 Europe/Berlin)
    Run->>Store: New and changed entries of the series catalog and the company registry
    Run->>Web: Feeds and news sitemaps of all due sources
    loop Up to 400 new items (press releases first), in turns across the sources
        Run->>Web: Article page (metadata, lead text), where permitted
        Run->>Gemini: Batches of 10 items, up to 4 at the same time
        Gemini-->>Run: Labels per item, company names resolved against the registry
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

**Run deadline.** The collectors start no new work 25 minutes after the start of the run (`RUN_DEADLINE_MINUTES`), so that the workflow commits the data before its timeout of 30 minutes. A collector that stops at the deadline has the status `partial` and continues in the next run; a collector that has not started by then is skipped. Items of the feeds that are not annotated by the deadline are stored without labels. The statistical collectors also have a time budget of about twice their usual duration (`ecb` 5 minutes, `bundesbank` 2, `eurostat` 6, `electricity` 2; none in `backfill` runs), so that a slow provider does not take the time of the collectors after it. A collector that reaches its budget stops in the same way; the next run starts with the series that were left over.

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
| `pipeline.yml` | Tuesdays and Fridays, 02:07 Europe/Berlin | Runs the due collectors (timeout 30 minutes), updates the overview and commits `data/` and `README.md` |
| `notify.yml` | After each `normal` or `backfill` run of `pipeline.yml` | Posts a summary of the run (status and records per collector, new and revised series, annotated items, Gemini tokens and estimated cost) as a commit comment that mentions the repository owner |
| `source_review.yml` | First day of every month, 07:17 Europe/Berlin | Checks the sources and proposes changes of `config/sources.toml` as a pull request; reports unregistered companies and stale series |
| `ci.yml` | Pull requests, pushes to `main` | Lint, tests and commit message checks |

**Notification email.** GitHub sends an email for the mention in the comment of `notify.yml` if email notifications for participating and @mentions are enabled (the default, under **Settings > Notifications** of the GitHub account). The summary is built by `scripts/run_summary.py` from the last line of `data/state/run_log.jsonl`; the cost estimate uses the list prices in that script.

**Source review.** `source_review.yml` (code in [src/source_review.py](src/source_review.py)) proposes changes of `config/sources.toml` as a pull request from the branch `source-review`; they take effect when the pull request is merged. The description lists every change with its reason.
- **Removals:** sources that are `blocked` or `tdm_reserved`, that are `broken` and still fail, that have no working feed left, whose robots.txt requires a crawl delay above 120 seconds, or that yielded no economic item in 90 days. A removed source keeps its entry with `removed` and `removed_reason`. To keep a source with low yield, set `keep = true` in its entry.
- **Fixes:** feeds that return HTTP 404 or 410, are disallowed by robots.txt or whose newest item is older than 180 days are removed; feeds that moved permanently get their new URL. Page fetching is turned off where robots.txt states a TDM reservation in natural language or requires a crawl delay above 10 seconds.
- **Additions:** Gemini with Google Search looks for the official press-release feeds of the federal economic institutions, of business associations, research institutes and trade unions, of the newsrooms of registered companies without a press source (the most frequently named first) and of trade publications for sectors without one. Each candidate is checked with the fetch rules of the pipeline: readable robots.txt, no TDM reservation, no bot protection, and recent items. At most five sources are added per review, with `added` set to the review date.
- **Exclusions:** rejected candidates are added to the `[[excluded]]` entries with their attributes, so that the search does not propose them again. Blocked, TDM-reserved, duplicate and irrelevant candidates stay excluded until the entry is changed by hand; every review checks the others again.
- **Registries:** the description lists company names of the annotations of the last 90 days that are not in `config/companies.toml`, and catalog series whose newest period is older than expected for their frequency. Add a company with its verified Wikidata id, or update a series in `config/series.toml` and record the change in the measurement log of [project_architecture.md](project_architecture.md#11-measurement-log).

The review sends about four Gemini requests with Google Search per month, which cost a few cents. A pull request opened with the `GITHUB_TOKEN` starts no workflows, so the review starts `ci.yml` on its branch. The next review rebuilds the branch, so merge or close the pull request before the first day of the next month.

**Manual runs.** The workflows can be started by hand: open the **Actions** tab, select **German Economics Pipeline** (or **Source Review**, **CI**), click **Run workflow**, and choose the branch and the inputs. The modes of `pipeline.yml`:
- `normal`: same as the scheduled run; commits the data.
- `backfill`: imports the history of all collectors except the feeds, without the weekly intervals, and commits it (timeout 90 minutes).
- `shadow`: runs on a copy of the state in a temporary folder and uploads the output as an artifact; nothing is committed.
- `dry-run`: runs the collectors without writing any data; the feeds collector reads the feeds and sitemaps only (no article pages, no Gemini calls).

The input `collectors` restricts a manual run to a comma-separated list of collectors, e.g. `feeds`; selected collectors run even if they are not due.

## Configuration

| Variable | Default | Purpose |
|---|---|---|
| `GEMINI_API_KEY` | none | Gemini API key (required for the annotation of news and press releases and for the search of the source review) |
| `GEMINI_MODEL` | `gemini-3.5-flash-lite` | Model for the annotation and the search of the source review; stored in every annotation record. A Gemini 3 or later model: the requests set a thinking level, which Gemini 2.5 models reject |
| `MAX_GEMINI_CALLS_PER_RUN` | 50 | Gemini requests per run, including retries |
| `MAX_ANNOTATIONS_PER_RUN` | 400 | News articles and press releases annotated per run; further new items are stored without labels |
| `GEMINI_CONCURRENCY` | 4 | Gemini requests sent at the same time; 1 for the free tier of the Gemini API |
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

Secrets are read from a `.env` file in the repository root (`GEMINI_API_KEY=...`); the file is listed in `.gitignore`. Local runs write to `~/Downloads/german_economics_dataset/` unless `--output-dir` is given; in GitHub Actions they write to `data/`. The collectors, in the order of a run, are `series_catalog`, `companies`, `feeds`, `ecb`, `bundesbank`, `eurostat`, `electricity`, `commodities` and `wikipedia_pageviews`.

## Continuous Integration

The `CI` workflow runs on every pull request and on pushes to `main`:

| Job | Checks |
|---|---|
| `Lint` | `uv.lock` matches `pyproject.toml`; `ruff check`; `actionlint` (including `shellcheck`) on the workflow files |
| `Tests` | The tests in `tests/` on Python 3.11 and 3.14. They run offline, with a fake web and a fake Gemini client, and check that every module imports, that the configuration files are valid and that the README matches the schema. |
| `Conventional Commits` | Every commit of a pull request follows the Conventional Commits format (pull requests only) |
| `CI passed` | Succeeds only if all jobs above succeeded or were skipped; use it as the required status check of `main` |

Dependencies are managed with [uv](https://docs.astral.sh/uv/): `pyproject.toml` declares them, `uv.lock` pins them, and Dependabot proposes weekly updates. Run the checks locally before pushing:

```bash
uv lock --check
uv run ruff check .
uv run pytest
```

## Setup

1. Add the repository secret `GEMINI_API_KEY` under **Settings > Secrets and variables > Actions**.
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

The labels in `text_annotations` were produced with Google Gemini by this project.
