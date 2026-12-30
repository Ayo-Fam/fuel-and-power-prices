# Fuel and power prices

`prices-1.txt` holds the newest official prices of fuel at the pump and of power at home, for 18 Canadian cities, the United States, 35 countries with fuel prices and 39 with power prices. It is made again once a day and changes only when an office publishes something new. Every price has the day, month or half-year it is from.

## What the lines say

| Line | Fields |
|---|---|
| `canada`, `america`, `homes` | the date of the lines `gas`, `area` and `home` |
| `gas` | city, regular, premium, diesel, in tenths of a cent a litre |
| `area` | city, state or region, regular, premium, diesel, in thousandths of a dollar a gallon |
| `home` | state, power at home in hundredths of a cent for a kilowatt hour |
| `fuel` | country, money, petrol 95, diesel, in thousandths of the money a litre, date |
| `power` | country, money, power at home in ten-thousandths of the money for a kilowatt hour, date |
| `end` | how many lines stand before it |

A dash means that no price is published.

## Where the prices come from

The figures were taken out of these publications and written in one form. Prices of the European Commission were changed from euros to the money of each country with the rate beside them. None of these offices has checked or approved this file.

- Canada: Statistics Canada, table [18-10-0001-01](https://www150.statcan.gc.ca/n1/tbl/csv/18100001-eng.zip), [Statistics Canada Open Licence](https://www.statcan.gc.ca/en/terms-conditions/open-licence). This does not constitute an endorsement by Statistics Canada of this product.
- United States: U.S. Energy Information Administration, [Gasoline and Diesel Fuel Update](https://www.eia.gov/petroleum/gasdiesel/) and [Electric Power Monthly](https://www.eia.gov/electricity/monthly/), table 5.6.A
- European Union: European Commission, [Weekly Oil Bulletin](https://energy.ec.europa.eu/data-and-analysis/weekly-oil-bulletin_en), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), changed as said above
- Power in Europe: Eurostat, [nrg_pc_204](https://ec.europa.eu/eurostat/databrowser/view/nrg_pc_204/default/table), households of 2,500 to 5,000 kWh a year with all taxes, [terms](https://ec.europa.eu/eurostat/help/copyright-notice)
- United Kingdom: [weekly road fuel prices](https://www.gov.uk/government/statistics/weekly-road-fuel-prices). Contains public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).
- Switzerland: Federal Statistical Office, [average prices of energy](https://www.bfs.admin.ch/asset/de/su-d-05.02.91), [terms](https://www.bfs.admin.ch/bfs/en/home/fso/swiss-federal-statistical-office/terms-of-use.html)
- Norway: Statistics Norway, [table 09654](https://www.ssb.no/en/statbank/table/09654/), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- Ukraine: [State Statistics Service of Ukraine](https://stat.gov.ua/en), average prices, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- Uruguay: ANCAP, [fuel prices](https://catalogodatos.gub.uy/dataset/556beb30-02fc-4d06-909a-f42083c89ef7), Licencia de Datos Abiertos
- Malaysia: Ministry of Finance, [data.gov.my](https://data.gov.my/data-catalogue/fuelprice), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- Taiwan: CPC Corporation, [data.gov.tw](https://data.gov.tw/en/license), Open Government Data License
- Hong Kong: Consumer Council, [oil price watch](https://www.consumer.org.hk/pricewatch/oilwatch/opendata/oilprice.json), [data.gov.hk terms](https://data.gov.hk/en/terms-and-conditions)

The licence of each source holds for its figures. There is no warranty: check a price with its source before you rely on it.

## Local verification

See [E.D.I.T.H. checks](docs/EDITH.md) for local setup and pull request verification.
