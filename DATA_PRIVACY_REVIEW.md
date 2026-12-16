# Data privacy and redistribution review

## Promotion status

**Do not promote this repository publicly until the challenge owner confirms that the included samples and geolocation package may be redistributed.** Challenge rules restrict redistribution of the full dataset, and permission for the checked-in sample files and coordinates cannot be inferred from anonymisation.

## Potentially restricted material

| Paths | Schema categories observed |
|---|---|
| `data/AP-info-v2-2025-06-13T14_45_01+02_00-ANON.json` | Access-point identifiers and names, IP address fields, serial/controller/network identifiers, site/group labels, status and operational metrics |
| `data/client-info-2025-04-09T11_47_24+02_00-10487-ANON.json` | Device/MAC and IP address fields, hostname/name/user fields, network/site identifiers, connection metadata and signal measurements |
| `geolocation_package/data/aps_geolocalizados_wgs84.geojson`; `geolocation_package/data/aps_geolocalizados_etrs89.geojson` | Geolocated access-point records and coordinates |
| `samples/anonymized/ss` | Anonymised sample supplied with the project; format and redistribution status require owner review |
| `starter_kits/` and `web/templates/` heatmap HTML | Derived visualisations that may expose the locations or distribution of access points |
| `docs/CHALLENGE.md`, `docs/DATA_DICTIONARY.md`, `USAGE_GUIDE.md`, `geolocation_package/docs/`, `geolocation_package/README.md` | Organiser or GIS service documentation; redistribution terms should be confirmed |

## Handling

- This review records field categories, not personal or operational values.
- No data, maps, or Git history were removed or rewritten.
- The repository owner should obtain written permission and review whether derived maps or examples expose restricted locations before public promotion.
- Keep the repository private until authorization is confirmed if the data cannot be redistributed.
