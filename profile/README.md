# San Francisco Data

<p align="center" width="100%">
  <img height="250" src="https://github.com/city-of-san-francisco/.github/blob/main/assets/logo.svg" />
</p>


<p align="center" width="100%">
   <a href="https://github.com/city-of-san-francisco/license"><img height="20" src="https://img.shields.io/badge/license-SF-blue.svg"/></a>
</p>

San Francisco Data is an independent open-source collection of civic data guides, developer tools, and 3D examples for San Francisco. Query public datasets through [DataSF](https://data.sf.gov/) and its Socrata API, or use Vim3D to turn public map layers, terrain, and reusable models into scenes.

> This project is not affiliated with the City and County government.

**Working with an AI agent?** Start with the [Agent Skills Quickstart](https://github.com/city-of-san-francisco/.github/blob/main/AGENT_SKILLS.md) for installable skills and prompts you can paste into your agent.

## 3D San Francisco scenes

Explore open-source San Francisco scenes built with [vim3d-sf-starter](https://github.com/city-of-san-francisco/vim3d-sf-starter), live DataSF layers, and procedural landmark models:

<table>
  <tr>
    <td align="center" width="33%">
      <a href="https://github.com/city-of-san-francisco/vim3d-sf-starter"><img src="https://raw.githubusercontent.com/city-of-san-francisco/assets/main/renders/sf-skyline-sunset.jpg" alt="Downtown San Francisco skyline at sunset" width="280" /></a><br />
      <sub>Downtown Skyline</sub>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/city-of-san-francisco/vim3d-sf-starter"><img src="https://raw.githubusercontent.com/city-of-san-francisco/assets/main/renders/bay-bridge-sunset.jpg" alt="Bay Bridge sunset view toward downtown San Francisco" width="280" /></a><br />
      <sub>Bay Bridge Sunset</sub>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/city-of-san-francisco/vim3d-sf-starter"><img src="https://raw.githubusercontent.com/city-of-san-francisco/assets/main/renders/ferry-building.jpg" alt="Ferry Building and Embarcadero" width="280" /></a><br />
      <sub>Ferry Building</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <a href="https://github.com/city-of-san-francisco/vim3d-sf-starter"><img src="https://raw.githubusercontent.com/city-of-san-francisco/assets/main/renders/grace-cathedral.jpg" alt="Grace Cathedral on Nob Hill" width="280" /></a><br />
      <sub>Grace Cathedral</sub>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/city-of-san-francisco/vim3d-sf-starter"><img src="https://raw.githubusercontent.com/city-of-san-francisco/assets/main/renders/coit-tower.jpg" alt="Coit Tower on Telegraph Hill" width="280" /></a><br />
      <sub>Coit Tower</sub>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/city-of-san-francisco/vim3d-sf-starter"><img src="https://raw.githubusercontent.com/city-of-san-francisco/assets/main/renders/golden-gate-park.jpg" alt="Golden Gate Park aerial view" width="280" /></a><br />
      <sub>Golden Gate Park</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="https://github.com/city-of-san-francisco/vim3d-sf-starter/blob/main/.agents/skills/sf-zoning-envelope/SKILL.md"><img src="https://raw.githubusercontent.com/city-of-san-francisco/assets/main/renders/downtown-zoning.jpg" alt="Downtown zoning districts and translucent height envelopes" width="280" /></a><br />
      <sub>Downtown Zoning</sub>
    </td>
    <td align="center" width="50%">
      <a href="https://raw.githubusercontent.com/city-of-san-francisco/assets/main/renders/downtown-zoning-closeup.jpg"><img src="https://raw.githubusercontent.com/city-of-san-francisco/assets/main/renders/downtown-zoning-closeup.jpg" alt="Close-up of height envelopes and color-coded buildings" width="280" /></a><br />
      <sub>Height Envelope Close-Up</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="https://raw.githubusercontent.com/city-of-san-francisco/assets/main/renders/downtown-zoning-live-before-after.jpg"><img src="https://raw.githubusercontent.com/city-of-san-francisco/assets/main/renders/downtown-zoning-live-before-after.jpg" alt="Live zoning layers before and during a camera pan" width="280" /></a><br />
      <sub>Live Layers While Panning</sub>
    </td>
    <td align="center" width="50%">
      <a href="https://github.com/city-of-san-francisco/vim3d-sf-starter#civic-pulse-development-and-311-in-soma"><img src="https://raw.githubusercontent.com/city-of-san-francisco/assets/main/renders/civic-pulse-overview-and-zoom.jpg" alt="Overview and low-angle views of SoMa showing development projects and 311 cases" width="280" /></a><br />
      <sub>Civic Pulse</sub>
    </td>
  </tr>
</table>

## Start here

**Query DataSF.** Fetch one row from the Registered Business Locations dataset (no token needed for this example):

```sh
curl --fail --silent --show-error 'https://data.sf.gov/resource/g8m3-pdis.json?$limit=1'
```

**Build a 3D scene.** With Git, Node.js 22, and pnpm 10.34.5:

```sh
git clone https://github.com/city-of-san-francisco/vim3d-sf-starter.git
cd vim3d-sf-starter
pnpm install --frozen-lockfile
pnpm scene --list
pnpm scene alamo-square --offline
```

The generated scene is at `packages/sf-scenes/dist/alamo-square.vim3d`. Offline mode keeps the authored scene geometry and skips live data layers. For live vector layers without elevation, run `pnpm scene alamo-square --flat`.

## Repositories

| Repository | What you'll find |
| --- | --- |
| [San Francisco Civic Data & APIs](https://github.com/city-of-san-francisco/city-of-san-francisco) | Developer reference for DataSF, transit, 311, housing, and other public datasets and APIs. |
| [vim3d-sf-starter](https://github.com/city-of-san-francisco/vim3d-sf-starter) | Scene recipes, DataSF loaders, procedural models, and agent skills. |
| [sf-boilerplates](https://github.com/city-of-san-francisco/sf-boilerplates) | Templates for scaffolding PostgreSQL workspaces and modules with pgpm. |
| [sf-rag-utils](https://github.com/city-of-san-francisco/sf-rag-utils) | A pgpm workspace for database-backed AI applications, with PostgreSQL development and testing skills. |
| [housing-hub](https://github.com/city-of-san-francisco/housing-hub) | A civic-tech workspace for making San Francisco housing data easier to use. |
| [where2liv](https://github.com/city-of-san-francisco/where2liv) | A home energy cost estimator and route-planning project. |
| [The San Francisco License](https://github.com/city-of-san-francisco/license) | A permissive open-source software license. Check dataset terms separately. |

To contribute, open an issue or pull request in the repository that owns the docs, tool, or scene you want to improve.
