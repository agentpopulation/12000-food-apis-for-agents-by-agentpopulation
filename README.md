<p align="center"><img src="assets/banner.svg" width="100%" alt="Food: 12,593 API endpoints for AI agents. agentpopulation.com."></p>

# Food API endpoints

**12,593 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 1,847 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Food_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 12,593.

Selection rule: rows whose title contains one of these words: `food, grocery, restaurant, restaurants`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Food_API_Endpoints_AgentPopulation_part01.csv.gz` | 12,593 |
| `data/Food_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Food_API_Services_AgentPopulation.csv` | 1,847 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| GIS Online at UCLA (ArcGIS Online) | services7.arcgis.com | 899 |
| data.austintexas.gov | data.austintexas.gov | 380 |
| data.ssb.no | data.ssb.no | 300 |
| FAMIS (ArcGIS Online) | services.arcgis.com | 186 |
| ArcGIS organization T1XS85Rf93qeUx9G | services1.arcgis.com | 142 |
| open.canada.ca | open.canada.ca | 132 |
| ArcGIS organization W1uyphp8h2tna3qJ | services5.arcgis.com | 125 |
| ArcGIS organization Gs01XZPFhKUG8tKU | services6.arcgis.com | 125 |
| ArcGIS organization N2H1hkiSMdT1qWYn | services2.arcgis.com | 120 |
| ArcGIS organization 9NvE8jKNWWlDGsUJ | services1.arcgis.com | 113 |

## Examples

- [Food Security in Edmonton - Edmonton Insight Community](https://data.edmonton.ca/resource/23rc-59zb.json?$limit=5) · data.edmonton.ca · 2026-12-16
- [BK Queens Food Retail XYTableToPoint](https://services6.arcgis.com/OO2s4OoyCZkYJ6oE/arcgis/rest/services/BQLTGardenMap_WFL1/FeatureServer/25/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization OO2s4OoyCZkYJ6oE · 2026-12-17
- [Food Security Safety Nets](https://services3.arcgis.com/t6lYS2Pmd8iVx1fy/arcgis/rest/services/ICA_Programme/FeatureServer/5/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · United Nations World Food Programme (ArcGIS Online) · 2026-12-19
- [Summer Food Site Programs](https://services6.arcgis.com/YiYgdkd4bHHJucKb/arcgis/rest/services/HFDK_Map_2023_Copy_WFL9_8/FeatureServer/12/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization YiYgdkd4bHHJucKb · 2026-12-19
- [Operational/FSM / FOOD ASSISTANCE](https://maps.alachuacounty.us/server/rest/services/Operational/FSM/MapServer/57/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · maps.alachuacounty.us · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 12,061, xml 240, csv 186, geojson 106.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
