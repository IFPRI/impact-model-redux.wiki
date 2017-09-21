### Translations

Before being displayed on the site, all information stored on the elasticsearch database will be matched (or attempt to be matched) with a translation from the `app/assets/data/translation.csv` file. If a raw value from the left column is found, the value in right column is displayed. This information is fully customizable.

### Aggregations
#### Commodity and Region Tree

The same files which are used to creating commodity groups, subcontinents, and continents when uploading the data,
`raw/aggregation_commodity.csv` and `raw/aggregation_region.csv`, are used to create the dropdown menus on the site.

Column order is important in both files.

##### aggregation_commodity

Two columns:
- Group: commodity group names
- Commodity: matches IMPACT commodity names (minus the first letter 'j' or 'c')

##### aggregation_region

Note that "region" is used synonymously with "country" in reference to this data.

Three columns:
- id: not used for elasticsearch or dropdowns (but needed to match format of geo-aggregations)
- region: matches IMPACT region name
- continent: continent for the matching region
- subcontinent: subcontinent for the matching region
