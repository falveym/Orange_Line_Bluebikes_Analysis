# Do Orange Line Delays Affect Bluebikes Demand at Nearby Stations?

DATA 3125 Individual Project, Fall 2026, Mike Falvey

## Abstract

This project asks whether longer gaps between MBTA Orange Line trains change how quickly bikes leave Bluebikes docks near the line. Train arrivals and dock availability were collected from public real-time feeds on two segments: Forest Hills to Ruggles, which runs beside the Southwest Corridor bike path, and Malden Center to Sullivan Square, which has no parallel path. A linear regression using recent headways, time features and segment predicts the 15-minute change in available bikes and is compared with a time-of-day baseline using RMSE and R². Results are in progress.

## Repository structure

| Folder | Contents |
|---|---|
| `report/` | Report in Word and PDF (IEEE template) |
| `data/` | Collected arrivals and dock-availability CSV files |
| `picture/` | Figures used in the report (PNG) |
| `code/` | Jupyter notebook with all analysis code |

## Data citation

- Massachusetts Bay Transportation Authority, GTFS-Realtime VehiclePositions feed. https://www.mbta.com/developers/gtfs-realtime
- Massachusetts Bay Transportation Authority, LAMP subway on-time performance data. https://performancedata.mbta.com
- Bluebikes (Lyft), GBFS `station_status` and `station_information` feeds. https://gbfs.lyft.com/gbfs/1.1/bos/en/station_status.json and https://gbfs.lyft.com/gbfs/1.1/bos/en/station_information.json
- Data collected daily, 4:45 a.m. to 1:30 a.m. Eastern, starting October 31, 2026, with the collectors in https://github.com/falveym/MBTA-OrangeLine-BikeShare
