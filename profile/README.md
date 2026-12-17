# San Francisco Data

<p align="center" width="100%">
  <img height="250" src="https://github.com/san-francisco-data/.github/blob/main/assets/logo.svg" />
</p>


<p align="center" width="100%">
   <a href="https://github.com/san-francisco-data/license"><img height="20" src="https://img.shields.io/badge/license-SF-blue.svg"/></a>
</p>

We want to make it easier to build for San Francisco by bringing public APIs, open datasets, and starter kits together in one place. Whether you're exploring a neighborhood or building a civic tool, start here and build on what's already available.

> San Francisco Data is an independent community project and is not affiliated with or endorsed by the City and County of San Francisco.

## APIs & Civic Data

Start with the [San Francisco Civic Data & APIs catalog](https://github.com/san-francisco-data/san-francisco-data) to find datasets and API guides for city services, housing, transportation, public safety, and more.

### Try the APIs

Run any of these commands to fetch a small JSON sample from [DataSF](https://data.sf.gov/) without an API token:

```sh
# 311 service requests
curl -fsS 'https://data.sf.gov/resource/vw6y-z8j6.json?$limit=3'

# Building permits for new construction
curl -fsS 'https://data.sf.gov/resource/p4e4-a5a7.json?permit_type_definition=new%20construction&$limit=3'

# Zoning districts
curl -fsS 'https://data.sf.gov/resource/3i4a-hu95.json?$limit=3'

# Registered business locations
curl -fsS 'https://data.sf.gov/resource/g8m3-pdis.json?$limit=3'
```

For Bay Area transit, get a free API key from [511 Open Data](https://511.org/open-data/transit), then replace `YOUR_KEY` to list transit operators:

```sh
curl -fsS 'https://api.511.org/transit/gtfsoperators?api_key=YOUR_KEY'
```

## Repositories / Starter Kits

| Repository | What you'll find |
| --- | --- |
| [san-francisco-data](https://github.com/san-francisco-data/san-francisco-data) | Developer reference for DataSF, transit, 311, housing, and other public datasets and APIs. |
| [sf-boilerplates](https://github.com/san-francisco-data/sf-boilerplates) | Templates for scaffolding PostgreSQL workspaces and modules with pgpm. |
| [sf-rag-utils](https://github.com/san-francisco-data/sf-rag-utils) | A pgpm workspace for database-backed AI applications, with PostgreSQL development and testing skills. |
| [housing-hub](https://github.com/san-francisco-data/housing-hub) | A civic-tech workspace for making San Francisco housing data easier to use. |
| [where2liv](https://github.com/san-francisco-data/where2liv) | A home energy cost estimator and route-planning project. |
| [sf-3d](https://github.com/san-francisco-data/sf-3d) | San Francisco 3D Examples: runnable scene recipes, DataSF loaders, and procedural models. |
| [license](https://github.com/san-francisco-data/license) | The San Francisco License for open-source software. Check dataset terms separately. |

**Working with an AI agent?** Start with the [Agent Skills Quickstart](https://github.com/san-francisco-data/.github/blob/main/AGENT_SKILLS.md) for installable skills and prompts you can paste into your agent.

## Civic Data Showcase

See how public data can help explain zoning, housing, city services, and more. Each scene links to its data sources and a runnable example in [San Francisco 3D Examples](https://github.com/san-francisco-data/sf-3d).

<table>
  <tr>
    <td align="center" width="33%">
      <img src="https://raw.githubusercontent.com/san-francisco-data/assets/main/renders/downtown-zoning.jpg" alt="Downtown zoning districts and translucent height envelopes" width="280" /><br />
      <strong>Downtown Zoning</strong><br />
      <sub><a href="https://data.sf.gov/d/3i4a-hu95">Zoning Districts</a> and <a href="https://data.sf.gov/d/h9wh-cg3m">Height and Bulk Districts</a></sub><br />
      <sub><a href="https://github.com/san-francisco-data/sf-3d/blob/main/.agents/skills/sf-zoning-envelope/SKILL.md">Run example</a></sub>
    </td>
    <td align="center" width="33%">
      <img src="https://raw.githubusercontent.com/san-francisco-data/assets/main/renders/civic-pulse-overview-and-zoom.jpg" alt="Overview and low-angle views of SoMa showing development projects and 311 cases" width="280" /><br />
      <strong>Civic Pulse</strong><br />
      <sub><a href="https://data.sf.gov/d/6jgi-cpb4">Development Pipeline</a> and <a href="https://data.sf.gov/d/vw6y-z8j6">311 Cases</a></sub><br />
      <sub><a href="https://github.com/san-francisco-data/sf-3d#civic-pulse-development-and-311-in-soma">Run example</a></sub>
    </td>
    <td align="center" width="33%">
      <img src="https://raw.githubusercontent.com/san-francisco-data/assets/main/renders/embarcadero-flood-storm-surge.jpg" alt="Modeled storm-surge inundation along the Embarcadero and at the Ferry Building" width="280" /><br />
      <strong>Embarcadero Flood Simulation</strong><br />
      <sub><a href="https://data.sf.gov/d/ynuv-fyni">Building Footprints</a> and <a href="https://tidesandcurrents.noaa.gov/datums.html?id=9414290">NOAA San Francisco tidal datums</a></sub><br />
      <sub><a href="https://github.com/san-francisco-data/sf-3d/blob/main/.agents/skills/embarcadero-flood-sim/SKILL.md">Run example</a></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="https://raw.githubusercontent.com/san-francisco-data/assets/main/renders/sf-permits-housing-hero.png" alt="Housing permit and affordable housing pipeline markers across the skyline from SoMa" width="280" /><br />
      <strong>Housing Permits</strong><br />
      <sub><a href="https://data.sf.gov/d/p4e4-a5a7">Building Permits</a> and the <a href="https://data.sf.gov/d/aaxw-2cb8">Affordable Housing Pipeline</a></sub><br />
      <sub><a href="https://github.com/san-francisco-data/sf-3d#housing-permits-and-the-affordable-housing-pipeline">Run example</a></sub>
    </td>
    <td align="center" width="33%">
      <img src="https://raw.githubusercontent.com/san-francisco-data/assets/main/renders/sf-public-safety-pulse.jpg" alt="Fire and EMS calls and SFPD incident counts over SoMa intersections" width="280" /><br />
      <strong>SF Public Safety Pulse</strong><br />
      <sub><a href="https://data.sf.gov/d/nuek-vuh3">Fire/EMS Calls</a> and <a href="https://data.sf.gov/d/wg3w-h783">SFPD Incident Reports</a></sub><br />
      <sub><a href="https://github.com/san-francisco-data/sf-3d#sf-public-safety-pulse">Run example</a></sub>
    </td>
    <td align="center" width="33%">
      <img src="https://raw.githubusercontent.com/san-francisco-data/assets/main/renders/sf-skyline-sunset.jpg" alt="Downtown San Francisco skyline at sunset" width="280" /><br />
      <strong>Downtown Skyline</strong><br />
      <sub><a href="https://data.sf.gov/d/ynuv-fyni">Building Footprints</a> with procedural landmarks</sub><br />
      <sub><a href="https://github.com/san-francisco-data/sf-3d#getting-started">Setup guide</a> · <a href="https://github.com/san-francisco-data/sf-3d/blob/main/packages/sf-scenes/districts/bay-bridge-sunset.fbp.json">Scene recipe</a></sub>
    </td>
  </tr>
</table>

To run the Downtown Skyline example, follow the setup guide above and run `pnpm scene bay-bridge-sunset` from the `sf-3d` checkout. The flood simulation is an illustrative scenario, not a forecast.

To contribute, open an issue or pull request in the repository that owns the docs, tool, or scene you want to improve.
