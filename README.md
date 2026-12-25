# U.S. Military Campgrounds (FamCamps) & Lodging — Open GPS POI Dataset

Free, schema-validated **GPX, KML, CSV, and JSON** GPS Point-of-Interest datasets covering **351 U.S. military lodging facilities** (including **151 FamCamps / RV Parks across 42 states**, **44 MWR cabins/cottages**, DoD hotels, and Armed Forces Recreation Centers), maintained by **[USMilTravel.com](https://usmiltravel.com/)**.

> **Disclaimer:** Independent open-data project. Not affiliated with, endorsed by, or operated by the U.S. Department of Defense (DoD), MWR, or any military service branch. GPS coordinates locate the facility or installation — **always call the installation Visitor Control Center (VCC) and campground office to confirm the approved RV/commercial gate, height clearance, and patron eligibility before towing in.**

---

## Included Open-Data Files (`data/`)

| File | Format | Best Used With |
| :--- | :--- | :--- |
| `data/militarystay-campgrounds.gpx` | **GPX** | Garmin RV / DriveSmart, Rand McNally, OsmAnd, RV Trip Wizard |
| `data/militarystay-campgrounds.kml` | **KML** | Google Earth, Google My Maps, Gaia GPS |
| `data/militarystay-campgrounds.csv` | **CSV** | Spreadsheets, custom RV trip planners, POI Loader |
| `data/militarystay-directory.csv` | **CSV** | Full 351-facility lodging directory (FamCamps, cabins, DoD hotels, AFRC resorts) |
| `data/militarystay-directory.json` | **JSON** | Developers, mapping apps, and data analysis |
| `data/meta.json` | **JSON** | Dataset build timestamp (`lastBuilt`) |

---

## Live Interactive Tools & Guides on USMilTravel.com

- **Open Data Downloads & Docs**: [https://usmiltravel.com/data/](https://usmiltravel.com/data/)
- **Interactive Nationwide Military Lodging Map**: [https://usmiltravel.com/tools/interactive-military-lodging-map](https://usmiltravel.com/tools/interactive-military-lodging-map)
- **All 151 Military FamCamps & RV Parks**: [https://usmiltravel.com/stays/famcamps/](https://usmiltravel.com/stays/famcamps/)
- **Military Campgrounds Near Me by State**: [https://usmiltravel.com/guides/military-campgrounds-near-me-by-state](https://usmiltravel.com/guides/military-campgrounds-near-me-by-state)
- **RV Rotation & Booking Window Radar**: [https://usmiltravel.com/tools/rv-rotation-radar](https://usmiltravel.com/tools/rv-rotation-radar)
- **Base-to-Base PCS & RV Route Builder**: [https://usmiltravel.com/tools/pcs-base-route-builder](https://usmiltravel.com/tools/pcs-base-route-builder)
- **Verification Methodology & Official Sources**: [https://usmiltravel.com/how-we-verify](https://usmiltravel.com/how-we-verify)

---

## Quick Import Guide
- **Garmin RV / DriveSmart**: Copy `data/militarystay-campgrounds.gpx` into the `\Garmin\GPX\` folder (or import via Garmin POI Loader using the `.csv` file).
- **Google Earth / Google My Maps**: Click **Import** and upload `data/militarystay-campgrounds.kml`.
- **RV Trip Wizard / Roadtrippers**: Import `data/militarystay-campgrounds.gpx` as a custom POI layer.

## Report a Listing Update
Spotted a changed gate, closed campground, or updated MWR phone number? Open a GitHub Issue here or submit it directly at [https://usmiltravel.com/tools/report-a-listing-update/](https://usmiltravel.com/tools/report-a-listing-update/).

## License
Dataset released under **CC-BY-4.0** — free to use, share, and embed with attribution and a link to [https://usmiltravel.com/](https://usmiltravel.com/).
