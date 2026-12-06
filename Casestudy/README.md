# Shiraz case study data

This case study covers a three-day itinerary in Shiraz, Iran. Both files contain the same 235 location IDs, covering 114 points of interest (POIs), 69 restaurants, and 52 candidate hotels.

## Files

| File | Contents |
| --- | --- |
| [Shiraz_POIs.xlsx](Shiraz_POIs.xlsx) | Reference spreadsheet with the name, category, location ID, coordinates, opening and closing times, visit duration, and average rating for each location. Hotel visit durations are blank. |
| [Shiraz_Comp.dat](Shiraz_Comp.dat) | Model-ready instance prepared for the genetic algorithm. It contains the location sets, personalized scores, visit durations, time windows, and travel-time matrix. |

The spreadsheet's `label` column identifies the same locations used in the model input. IDs start with `p` for POIs, `r` for restaurants, and `h` for hotels.

## Travel times and personalized scores

The case-study method uses Euclidean distances between locations to estimate pairwise travel times. The model input stores the resulting travel-time estimates in minutes in the matrix `Tij`. Use the archived matrix when running the instance.

The personalized score `Pi` is the location's average rating multiplied by the traveler's preference weight for its category. Preference weights are on a scale from 1 to 10. In the archived instance, the multiplier is 5 for urban attractions, natural attractions, and restaurants, and 7 for shopping locations.

## Visit durations

The algorithm input uses the durations in `Vi`, measured in minutes.

| Category | Reference spreadsheet | Model input |
| --- | ---: | ---: |
| Restaurants | 60 | 60 |
| Natural attractions | 120 | 120 |
| Urban attractions | 120 | 120  |
| Shopping | 150 | 150 |

The reference spreadsheet lists `p16` (Zinat al-Molk Historical House) as an urban attraction with a 120-minute visit. The archived model input assigns it 150 minutes. Use the durations in the model input to reproduce this instance.
