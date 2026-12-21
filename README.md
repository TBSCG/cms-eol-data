# CMS and DXP end-of-life dates

Support end dates for enterprise content platforms, in one machine-readable file, each row linked to the vendor page it came from.

Covers Adobe Experience Manager, Sitecore, Optimizely, Magnolia, Drupal, Acquia, Kentico and Liferay.

Human-readable version, with notes and filters: [Platform end-of-life tracker](https://www.tbscg.com/resources/platform-end-of-life-tracker.html?utm_source=github&utm_medium=referral&utm_campaign=eol-data)

## Files
- `data/eol.json`: all rows, plus the date they were last checked
- `data/eol.csv`: the same rows as CSV

## Fields
| Field | Meaning |
|---|---|
| platform | Vendor platform name |
| product | Short product name |
| version | Version or hosting model |
| end_mainstream | End of mainstream or core support (ISO date), null if not published |
| end_extended | End of extended support (ISO date), null if not published |
| note | Conditions that change the date, in plain words |
| source_url | The vendor page the date comes from |
| checked | The date we last checked the vendor page |

Only rows confirmed on a vendor page are included. Dates change: always check `source_url` before you plan around one.

## Contributing
Spotted a changed date or a missing platform? Open an issue or a pull request with the vendor link. We recheck every row each month.

## Licence
Data under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit "TBSCG platform end-of-life tracker" with a link to https://www.tbscg.com/resources/platform-end-of-life-tracker.html

Maintained by [TBSCG](https://www.tbscg.com/?utm_source=github&utm_medium=referral&utm_campaign=eol-data), enterprise content specialists since 2003.
