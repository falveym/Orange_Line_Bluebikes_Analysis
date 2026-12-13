# Do Orange Line Delays Affect Bluebikes Demand at Nearby Stations?

DATA 3125 Individual Project, Fall 2026, Mike Falvey

## Abstract

This project asks whether longer gaps between MBTA Orange Line trains change how quickly bikes leave Bluebikes docks near the line. Train arrivals and dock availability were collected from public real-time feeds on two segments: Forest Hills to Ruggles, which runs beside the Southwest Corridor bike path, and Malden Center to Sullivan Square, which has no parallel path. A linear regression using recent headways, time features and segment predicts the 15-minute change in available bikes and is compared with a time-of-day baseline using RMSE and R². Data cover October 31 to December 11, 2026 (33 service days).

## Repository structure

| Folder | Contents |
|---|---|
| `report/` | Report in Word and PDF (IEEE template) |
| `data/` | Collected arrivals and dock-availability CSV files |
| `graph/` | Figures used in the report (PNG) |
| `code/` | Jupyter notebook with all analysis code |

## Running the analysis
Requires Python 3.10 or newer.
pip install -r requirements.txt
    python -m venv .venv
    source .venv/bin/activate        # Windows: .venv\Scripts\activate
    pip install -r requirements.txt
    cd code
    jupyter notebook analysis.ipynb

Run all cells. The figures are written to `graph/`.

## Data citation

- Massachusetts Bay Transportation Authority, GTFS-Realtime VehiclePositions feed. https://www.mbta.com/developers/gtfs-realtime
- Massachusetts Bay Transportation Authority, LAMP subway on-time performance data. https://performancedata.mbta.com
- Bluebikes (Lyft), GBFS `station_status` and `station_information` feeds. https://gbfs.lyft.com/gbfs/1.1/bos/en/station_status.json and https://gbfs.lyft.com/gbfs/1.1/bos/en/station_information.json
- Data collected daily, 4:45 a.m. to 1:30 a.m. Eastern, starting October 31, 2026, with the collectors in https://github.com/falveym/MBTA-OrangeLine-BikeShare

## Data

Collected with https://github.com/falveym/MBTA-OrangeLine-BikeShare and copied here unchanged.

### Contents

| Folder | Files | Dates |
|---|---|---|
| `raw/` | `arrivals_YYYY-MM-DD.csv`, `bikes_YYYY-MM-DD.csv` (collector) | 2026-10-31 to 2026-12-11 |
| `backfill/` | `lamp_arrivals_YYYY-MM-DD.csv` (MBTA LAMP) | 2026-10-31 to 2026-11-07 |

Collection hours: 04:45 to 01:30 America/New_York. Timestamps include their UTC offset.

### Gaps and caveats

- **No collector data for 2026-11-12 through 2026-11-20.** No files exist for those days.
- Before 2026-11-08 the collector did not record Ruggles northbound (70011). The south segment for Oct 31 to Nov 7 comes from `backfill/` instead. Keep LAMP rows and collector rows separate (or add a `source` column).
- Collector files are split by calendar day. LAMP files are split by service date, so trips after midnight stay with the day they started.
- Deduplicate arrivals on (service day, trip_id, stop_id). Before 04:45, the service day is the previous date.

### Schemas

**`raw/arrivals_*.csv`**: `timestamp,stop_id,trip_id,vehicle_id,direction`
- `stop_id`: 70030 Sullivan SB (north segment end), 70011 Ruggles NB (south segment end, from 2026-11-08), 70010 Ruggles SB (continuity only)
- `direction`: 0 = southbound (Forest Hills), 1 = northbound (Oak Grove)

**`raw/bikes_*.csv`**: `timestamp,station_id,segment,bikes,ebikes,docks,capacity`
- Polled every 5 min, for stations within 500 m of the segment stations
- `segment`: `north` or `south`
- `bikes` = GBFS `num_bikes_available` (includes e-bikes); `ebikes` is the electric subset
- `capacity` comes from station_information and need not equal bikes + docks

**`backfill/lamp_arrivals_*.csv`**: `timestamp,stop_id,trip_id,vehicle_id,direction,headway_trunk_seconds,dwell_time_seconds,service_date`
- The first five columns match the arrivals schema. `timestamp` is LAMP's `stop_timestamp` (Eastern, with offset).
- `headway_trunk_seconds` is LAMP's own headway, which you can use to check computed headways.
