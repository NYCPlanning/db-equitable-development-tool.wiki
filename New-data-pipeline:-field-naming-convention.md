When creating a new data pipeline conform to the established naming convention and data formatting for fields to enable joins across datasets.  The convention is modeled after the PLUTO standard, which is outlined in PLUTO's [data dictionary](https://www1.nyc.gov/assets/planning/download/pdf/data-maps/open-data/pluto_datadictionary.pdf?r=20v5).  This guide is not comprehensive and will continue to grow as new common fields emerge across EDDT datasets.

**General rules:**
* Use underscores (`_`) to separate words / abbreviations / phrases.  Do not use dashes (`-`) or camel case (`FooFoo`).
* The entire field name is in lower case.
* Use intuitive, established, or familiar abbreviations when possible and where appropriate.  Abbreviations are useful in reducing the length of a field name.  Take abbreviations from source data (i.e. Census), subject matter experts, and other related datasets.
* Ensure abbreviations are consistent.  If one field has an abbreviation for a word or phrase then that word or phrase should never be spelled out in another field.  Make sure that the same work and phase is represented by the same abbreviation across fields.

**Guidelines for specific categories:**

Quality of Life:
* If the indicator is part of a set (i.e. Health outcomes) include the abbreviation for that set:
     * Access to `foo` --> access
     * Educational outcomes --> edu
     * Health outcomes --> health
     * Public safety --> safety
* Include a concise word or phrase to describe the individual indicator, using the category and set, if applicable, for context.  For example, `edu_ela` would describe '3rd-8th grade students that are ELA proficient by where students live.'  Given that ELA is the only distinguishing feature for this indicator, this is all that needs to be communicated, and other details can be captured in the data dictionary.

**Geographic attributes**
| Field name | Data type | Output example | Description |
| :-------------: |:-------------:| :-----:|:-----|
| puma |`varchar(5)`|04013 | Five digit PUMA code; left padded with '0'|
| borough |`varchar(2)`|MN | Two character abbreviation of borough name |
| borocode |`numeric`| 4 | Code referring to the borough (1,2,3,4, or 5)|
| county | `text` | Kings | Name of the county |
| fips_county|`varchar(5)`|36001| US Census Bureau county code |
| city |`text`| NYC| Abbreviation of the city name |
| state | `text` | New York | Name of the state |
| fips_state |`numeric`| 36| US Census Bureau state code |

**Temporal attributes**
| Field name | Data type | Output example | Description |
| :-------------: |:-------------:| :-----:|:-----|
|date|`YYYY-MM-DD`|2020-09-15| Date the data was collected |
|year_week|`IYYY-IW`|2020-35| Week the data was collected |
|year_month|`YYYY-MM`|2020-09| Month the data was collected |

**Suffixes**
| Suffix | Data type | Output example | Description |
| :-------------: |:-------------:| :-----:|:-----|
| pct | `numeric` | 30.22 | Percentage/rates of attribute, in whole digits rounded to two decimal points |
| moe | `numeric` | 153 | Margin of error for attribute, in whole digits rounded to two decimal points |
| cv | `numeric` | 28.4 | Coefficient of variation for the attribute, in whole digits rounded to two decimal points |
| pct_moe | `numeric` | 153 | Coefficient of variation for the percent value of the attribute, in whole digits rounded to two decimal points |
* Counts or estimates are not given an abbreviation

**Other common attributes**
| Field name | Data type | Output example | Description |
| :-------------: |:-------------:| :-----:|:-----|
| income | `text` | $25,001-$50,000 | Binned income levels |

**Race and ethnicity**
| Value | Description |
| :-------------:|:-----|
| wnh | Denotes that the attribute represents the white non-hispanic population |
| bnh | Denotes that the attribute represents the black non-hispanic population |
| anh | Denotes that the attribute represents the asian non-hispanic population |
| onh | Denotes that the attribute represents the other non-hispanic population |
| hsp | Denotes that the attribute represents the hispanic population |
* Do not include an abbreviation for when there is no race / ethnicity breakdown; i.e. is for the total population

**Income**
| Value | Description |
| :-------------:|:-----|
| eli | Extremely low income |
| vli | Very low income |
| li | Low income |
| mi | Moderate income |
| midi | Middle income |
| hi | High income |

**Order of abbreviations**
1) Race and ethnicity abbreviation is before the statistical abbreviation (i.e. `..._whn_moe`)

