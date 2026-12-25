# NYC 311 Operations Analysis
## Business Insights Register

**Dataset:** `service_requests.csv`  
**Sample size:** 100,000 service-request records  
**Creation-date coverage:** 20–31 December 2025  
**Analysis tools:** Python, Pandas, NumPy and Matplotlib  
**Purpose:** Maintain a cumulative, evidence-based record of findings from the analysis.

> **Scope and interpretation:** The findings below describe this 100,000-record sample only. They should not be presented as annual or citywide rates. Request counts are not population-adjusted. A request marked Closed is not, by itself, proof of satisfactory resolution or customer satisfaction. Observed differences do not establish their causes.

---

## 1. Request volume and distribution

### 1.1 Daily request volume
- Total records: **100,000** across the 12-day creation-date window.
- Average daily volume: approximately **8,333** requests.
- Busiest sampled date: **30 December 2025**, with **10,078** requests.
- Quietest sampled date: **25 December 2025**, with **6,216** requests.
- Daily volumes varied during the sample period. The lower count on Christmas Day may be associated with holiday activity, but this analysis does not establish causation.

### 1.2 Complaint categories
The three most frequent complaint types were:
- **HEAT/HOT WATER:** 20,461
- **Illegal Parking:** 15,871
- **Noise - Residential:** 11,091

Together, these categories accounted for **47,423 requests (47.42%)** of the sample. Housing-related complaints, parking and residential noise were prominent sources of reported demand.

### 1.3 Borough distribution
| Borough | Requests | Share of all records |
|---|---:|---:|
| Brooklyn | 30,247 | 30.25% |
| Queens | 24,440 | 24.44% |
| Bronx | 22,382 | 22.38% |
| Manhattan | 19,255 | 19.26% |
| Staten Island | 3,620 | 3.62% |
| Unspecified | 56 | 0.06% |

Brooklyn and Queens together accounted for **54.69%** of the records. These are raw request counts, not population-adjusted complaint rates or direct measures of service quality.

### 1.4 Agency workload
The two agencies with the largest recorded workloads were:
- **New York City Police Department (NYPD):** 41,407
- **Department of Housing Preservation and Development (HPD):** 33,000

Together, they accounted for **74,407 requests (74.41%)**. This indicates workload concentration in the sample; it does not establish agency performance.

### 1.5 Request status
| Status | Requests |
|---|---:|
| Closed | 98,366 |
| In Progress | 1,076 |
| Open | 273 |
| Assigned | 148 |
| Pending | 121 |
| Started | 14 |
| Unspecified | 2 |

There were **98,366 Closed records (98.37%)** and **1,634 records (1.63%)** in other statuses. Closure status alone does not demonstrate that the underlying issue was fully resolved or that the requester was satisfied.

---

## 2. Resolution-time analysis

### 2.1 Overall resolution duration
After excluding six negative duration values from the derived `resolution_days` measure (without deleting their source records), there were **98,491 valid resolution durations**.

| Measure | Resolution duration |
|---|---:|
| Mean | 9.205 days |
| Median | 0.590 days (approximately 14.15 hours) |
| 25th percentile | 0.060 days |
| 75th percentile | 2.951 days |
| Maximum | 365.297 days |

The mean is substantially higher than the median, indicating that a relatively small number of long-running cases pull the average upward. The median is therefore a more representative measure of the typical observed duration in this sample.

### 2.2 Invalid negative durations
Six records had negative calculated durations. All six were associated with **NYCDOT / Street Light Condition**, with recorded closure dates earlier than creation dates. The negative values were set to missing in the derived `resolution_days` column. The original records were retained.

### 2.3 Resolutions taking more than 30 days
- **7,526 cases** took more than 30 days to resolve.
- This represented **7.64%** of the 98,491 valid resolution durations.

Some cases had durations exceeding 100 days. Long durations warrant further investigation, but the available analysis does not establish why individual cases took longer.

### 2.4 Long-resolution cases by agency
HPD accounted for **4,158 of the 7,526 cases** taking more than 30 days, or **55.25%** of these long-resolution cases. This is a count, not an agency-specific rate.

### 2.5 Agency over-30-day rates
| Agency | Valid resolutions | Over 30 days | Over-30-day rate |
|---|---:|---:|---:|
| Office of the Sheriff | 84 | 84 | 100.000% |
| Department of Education | 22 | 20 | 90.909% |
| Office of Technology and Innovation | 3 | 2 | 66.667% |
| Taxi and Limousine Commission | 726 | 471 | 64.876% |
| Department of Health and Mental Hygiene | 1,574 | 684 | 43.456% |
| Department of Consumer and Worker Protection | 468 | 203 | 43.376% |
| Department of Buildings | 2,654 | 1,080 | 40.693% |
| Department of Parks and Recreation | 1,307 | 258 | 19.740% |
| HPD | 32,774 | 4,158 | 12.687% |
| Department of Transportation | 5,299 | 259 | 4.888% |
| Department of Environmental Protection | 3,952 | 115 | 2.910% |
| Department of Sanitation | 7,561 | 191 | 2.526% |
| Department of Homeless Services | 660 | 1 | 0.152% |
| NYPD | 41,407 | 0 | 0.000% |

The very high rates for the Office of the Sheriff, Department of Education and Office of Technology and Innovation are based on small denominators and should be interpreted cautiously. The Taxi and Limousine Commission and Department of Buildings also show high rates with larger samples, making them useful areas for further investigation. Rates alone do not control for differences in case mix or agency responsibilities. The NYPD result should not be interpreted as proof of perfect performance.

### 2.6 Complaint types with longer median resolution times
The comparison below was restricted to complaint types with at least 100 valid resolution records to reduce the influence of very small groups.

| Complaint type | Valid resolutions | Mean days | Median days |
|---|---:|---:|---:|
| Taxi Complaint | 197 | 220.60 | 243.96 |
| For Hire Vehicle Complaint | 319 | 154.62 | 173.78 |
| Special Projects Inspection Team (SPIT) | 110 | 106.48 | 77.79 |
| Building/Use | 466 | 91.44 | 76.69 |
| Food Establishment | 318 | 56.36 | 61.28 |
| Boilers | 158 | 58.04 | 57.15 |
| Smoking or Vaping | 239 | 43.79 | 55.12 |
| GENERAL | 924 | 48.20 | 24.00 |
| APPLIANCE | 591 | 46.90 | 21.15 |
| UNSANITARY CONDITION | 2,886 | 39.30 | 17.86 |
| DOOR/WINDOW | 1,351 | 39.55 | 17.08 |
| FLOORING/STAIRS | 647 | 35.38 | 16.23 |
| Consumer Complaint | 468 | 19.03 | 15.95 |
| WATER LEAK | 1,171 | 34.64 | 15.37 |
| SAFETY | 297 | 34.00 | 14.69 |

Taxi Complaint, For Hire Vehicle Complaint and Building/Use had particularly high median durations among the categories shown. High-volume housing-related categories such as UNSANITARY CONDITION and DOOR/WINDOW also had substantial numbers of valid resolutions and notable median durations. These patterns identify categories for further review; they do not explain the causes of delay.

### 2.7 Resolution duration by borough
| Borough | Valid resolutions | Mean days | Median days |
|---|---:|---:|---:|
| Unspecified | 53 | 48.70 | 4.94 |
| Bronx | 22,211 | 9.11 | 1.18 |
| Manhattan | 18,598 | 12.46 | 1.05 |
| Staten Island | 3,563 | 8.55 | 0.87 |
| Brooklyn | 29,946 | 8.18 | 0.43 |
| Queens | 24,120 | 8.08 | 0.20 |

Among the five named boroughs, the Bronx had the highest median duration (**1.18 days**) and Queens the lowest (**0.20 days**). Manhattan had the highest mean (**12.46 days**). The difference between means and medians suggests that long-running cases influence average durations. Agency mix and complaint mix may contribute to borough differences; these figures alone do not establish comparative service quality.

---

## 3. Outstanding service requests

For this analysis, outstanding records were identified as records whose status, after trimming whitespace and converting to lowercase, was not `closed`.

### 3.1 Overall outstanding workload
- Outstanding records: **1,634**.
- Share of the 100,000-record sample: **1.634%**.

### 3.2 Outstanding requests by agency
| Agency | Outstanding requests |
|---|---:|
| EDC | 592 |
| DOT | 254 |
| HPD | 226 |
| DPR | 202 |
| TLC | 111 |
| DEP | 88 |
| DSNY | 65 |
| DOHMH | 50 |
| DOB | 44 |
| NYPD | 2 |

EDC accounted for **36.23%** of all outstanding records. The four largest groups (EDC, DOT, HPD and DPR) together accounted for **77.97%** of outstanding requests.

### 3.3 Age of outstanding requests
| Measure | Age in days |
|---|---:|
| Count | 1,634 |
| Mean | 371.10 |
| Median | 371.00 |
| 25th percentile | 367.68 |
| 75th percentile | 374.70 |
| Minimum | 365.37 |
| Maximum | 377.17 |

The outstanding records were concentrated in a relatively narrow age range of approximately 365–377 days. This finding describes the records in this sample and should not be generalised to all current NYC 311 outstanding requests.

### 3.4 Outstanding request age by agency
Mean outstanding-request ages ranged from approximately **370.35 days (TLC)** to **371.55 days (DOHMH)**. The small spread (about 1.19 days) indicates broadly similar record ages across the listed agencies in this sample. It does not establish that one agency performs better or worse.

### 3.5 Outstanding requests by complaint type
The most frequent outstanding complaint category was **Noise - Helicopter**, with **592 records**, representing **36.23%** of all outstanding requests.

Other notable categories included:
- Street Condition: 122
- Traffic Signal Condition: 79
- Root/Sewer/Sidewalk Condition: 66
- Overgrown Tree/Branches: 63
- Street Light Condition: 51
- Taxi Complaint: 43
- For Hire Vehicle Complaint: 43

All **592 Noise - Helicopter** outstanding records were assigned to **EDC**. The ten inspected sample records in this group showed creation dates of 31 December 2025 and status `In Progress`, across Manhattan, Brooklyn, Queens and Staten Island. This ten-record inspection is illustrative, not a separate full-population validation of every field.

---

## 4. Data quality and analytical cautions

- The dataset contains 100,000 records and 44 source columns.
- No fully duplicated rows were identified in the initial duplicate check.
- No duplicated `unique_key` values were identified.
- Several source columns have substantial missingness. Missing values were not automatically treated as zero or replaced without a justified rule.
- `due_date` was missing for 99,643 records (99.643%); its missingness was preserved.
- `incident_zip` and `bbl` were converted to string types to preserve identifier semantics; `council_district` was converted to nullable integer.
- Six negative derived resolution durations were set to missing without deleting their source records.
- Complaint and agency comparisons can be affected by different case mixes, responsibilities and sample sizes.
- Borough counts were not adjusted for population.
- A Closed status is an administrative status and is not a direct customer-satisfaction measure.

---

## 5. Follow-up questions for future analysis

1. What case characteristics explain the high over-30-day proportions observed for selected agencies and complaint types?
2. How do resolution patterns vary when comparing like-for-like complaint categories across agencies and boroughs?
3. What is the operational context of the outstanding Noise - Helicopter records assigned to EDC?
4. Can a longer and consistently sampled date range establish whether the observed patterns persist over time?
5. Are additional service-quality indicators, such as customer feedback or verified resolution outcomes, available?

---

**Documentation note:** Update this register only when new analysis produces verified results. Record the metric definition, denominator, sample size and relevant limitations alongside each new finding.
