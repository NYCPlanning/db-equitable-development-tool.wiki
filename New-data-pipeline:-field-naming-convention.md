When creating a new data pipeline conform to the established naming convention and data formatting for fields to enable joins across datasets.  The convention is modeled after the PLUTO standard, which is outlined in PLUTO's [data dictionary](https://www1.nyc.gov/assets/planning/download/pdf/data-maps/open-data/pluto_datadictionary.pdf?r=20v5).  This guide is not comprehensive and will continue to grow as new common fields emerge across EDDT datasets.

**General rules:**
* Use underscores (`_`) to separate words / abbreviations / phrases.  Do not use dashes (`-`) or camel case (`FooFoo`).
* If two or three words are at the same level of importance they can be concatenated and do not need to be seperated with an underscore.
* The entire field name is in lower case.
* Use intuitive, established, or familiar abbreviations when possible and where appropriate.  Abbreviations are useful in reducing the length of a field name.  Take abbreviations from source data (i.e. Census), subject matter experts, and other related datasets.
* Ensure abbreviations are consistent.  If one field has an abbreviation for a word or phrase then that word or phrase should never be spelled out in another field.  Make sure that the same work and phase is represented by the same abbreviation across fields.

**Order of words and abbreviations:**

subcategory_variable_subgroup_measure_variance

* Words and abbreviations in the field name are ordered in descending order of level of descriptiveness.  For example, if the indicator is part of a set within a category, you would first name the set, then the indicator, then any other descriptors, such as if the field is specific to race/ethnic group or if it is a percent.
* The variable can include a year if applicable
* The subcategory, subgroup, and variance tokens are only added if applicable
* The length of the variable token varies based on what needs to be described (i.e. `lep`, `edu_ela`, and `units_occupied_owner_2000`)  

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

**Measure**
| Value | Data type | Output example | Description |
| :-------------: |:-------------:| :-----:|:-----|
| count | `numeric` | 30.22 | The count or estimate of attribute, in whole digits rounded to two or zero decimal points depending on the attribute |
| pct | `numeric` | 30.22 | Percentage/rates of attribute, in whole digits rounded to two decimal points |
| rate | `numeric` | 153 | The rate of an attribute (i.e. per 100,000 residents), in whole digits rounded to two or zero decimal points depending on the attribute |
| index | `numeric` | 28.4 | Indicates that the value is an index, in whole digits rounded to zero decimal points |
| median | `numeric` | 153 | Indicates that the value is an median, in whole digits rounded to two decimal points or zero decimal points depending on the attribute|

**Variance**
| Suffix | Data type | Output example | Description |
| :-------------: |:-------------:| :-----:|:-----|
| moe | `numeric` | 153 | Margin of error for attribute, in whole digits rounded to two decimal points |
| cv | `numeric` | 28.4 | Coefficient of variation for the attribute, in whole digits rounded to two decimal points |

**Race and ethnicity aka Subgroup**
| Value | Description |
| :-------------:|:-----|
| wnh | Denotes that the attribute represents the white non-hispanic population |
| bnh | Denotes that the attribute represents the black non-hispanic population |
| anh | Denotes that the attribute represents the asian non-hispanic population |
| onh | Denotes that the attribute represents the other non-hispanic population |
| hsp | Denotes that the attribute represents the hispanic population |
* Do not include an abbreviation for when there is no race / ethnicity breakdown; i.e. is for the total population

**Race and ethnicity aka Subgroup**
| Value | Description |
| :-------------:|:-----|
| wnh | Denotes that the attribute represents the white non-hispanic population |
| bnh | Denotes that the attribute represents the black non-hispanic population |
| anh | Denotes that the attribute represents the asian non-hispanic population |
| onh | Denotes that the attribute represents the other non-hispanic population |
| hsp | Denotes that the attribute represents the hispanic population |
* Do not include an abbreviation for when there is no race / ethnicity breakdown; i.e. is for the total population

**Year**
| Value | Description |
| :-------------:|:-----|
| 2000 | Indicates that the attribute is derived from the 2000 Census |
| 2010 | Indicates that the attribute is derived from the 2010 Census |
| 2020 | Indicates that the attribute is derived from the 2020 Census |
| 0812 | Indicates that the attribute is derived from the 2008 to 2012 5 year ACS / PUMS |
| 1519 | Indicates that the attribute is derived from the 2015 to 2019 5 year ACS / PUMS |
* A year is only included in the field name if the attribute is reported for 2 or more time periods in the same file
* A year is not included if the attribute is only reported for 1 time period or a single cumulative time period
* The year value is always 4 characters

**Income**
| Value | Description |
| :-------------:|:-----|
| eli | Extremely low income |
| vli | Very low income |
| li | Low income |
| mi | Moderate income |
| midi | Middle income |
| hi | High income |

**Other common attributes**
| Field name | Data type | Output example | Description |
| :-------------: |:-------------:| :-----:|:-----|
| income | `text` | $25,001-$50,000 | Binned income levels |

