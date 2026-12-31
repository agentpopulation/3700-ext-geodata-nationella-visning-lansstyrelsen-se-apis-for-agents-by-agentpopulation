<p align="center"><img src="assets/banner.svg" width="100%" alt="ext-geodata-nationella-visning.lansstyrelsen.se: 3,781 API endpoints for AI agents. agentpopulation.com."></p>

# ext-geodata-nationella-visning.lansstyrelsen.se API endpoints

**3,781 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 1 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/ext_geodata_nationella_visning_lansstyrelsen_se_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 3,781.

Selection rule: rows of one service, `ext-geodata-nationella-visning.lansstyrelsen.se` (https://ext-geodata-nationella-visning.lansstyrelsen.se); rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-25 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/ext_geodata_nationella_visning_lansstyrelsen_se_API_Endpoints_AgentPopulation_part01.csv.gz` | 3,781 |
| `data/ext_geodata_nationella_visning_lansstyrelsen_se_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/ext_geodata_nationella_visning_lansstyrelsen_se_API_Services_AgentPopulation.csv` | 1 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| ext-geodata-nationella-visning.lansstyrelsen.se | ext-geodata-nationella-visning.lansstyrelsen.se | 3,781 |

## Examples

- [LST National interest – Highly developed coast (Chapter 4, Section 4 of the Envi](https://ext-geodata-nationella-visning.lansstyrelsen.se/arcgis/services/LST/LST_Riksintressen_EXT/MapServer/WMSServer?request=GetCapabilities&service=WMS) · ext-geodata-nationella-visning.lansstyrelsen.se · 2026-12-16
- [VM/VM\_Ekologisk\_status\_sarskild\_fororen\_amnen\_2016\_2021\_EXT / VM Särskilda föror](https://ext-geodata-nationella-visning.lansstyrelsen.se/arcgis/rest/services/VM/VM_Ekologisk_status_sarskild_fororen_amnen_2016_2021_EXT/FeatureServer/2/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ext-geodata-nationella-visning.lansstyrelsen.se · 2026-12-25
- [VM/VM\_paverkan\_diffusa\_kallor\_2016\_2021\_EXT / VM Diffusa källor Sjöar Transport](https://ext-geodata-nationella-visning.lansstyrelsen.se/arcgis/rest/services/VM/VM_paverkan_diffusa_kallor_2016_2021_EXT/FeatureServer/26/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ext-geodata-nationella-visning.lansstyrelsen.se · 2026-12-25
- [VM/VM\_Riskbedomning\_miljogifter\_2016\_2021\_EXT / VM Riskbedömning för särskilda f](https://ext-geodata-nationella-visning.lansstyrelsen.se/arcgis/rest/services/VM/VM_Riskbedomning_miljogifter_2016_2021_EXT/FeatureServer/2/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ext-geodata-nationella-visning.lansstyrelsen.se · 2026-12-25
- [SMHI/SMHI\_Klimatserier\_Forandrad\_lokal\_ars\_tillrinning\_RCP85\_EXT / SMHI Klimatse](https://ext-geodata-nationella-visning.lansstyrelsen.se/arcgis/rest/services/SMHI/SMHI_Klimatserier_Forandrad_lokal_ars_tillrinning_RCP85_EXT/FeatureServer/5/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ext-geodata-nationella-visning.lansstyrelsen.se · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 3,780, xml 1.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
