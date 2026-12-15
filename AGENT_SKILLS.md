# San Francisco Data: Agent Skills Quickstart

Pick a task, give your agent the matching skills, and paste a [starter prompt](#starter-prompts). Each skill is a `SKILL.md` with instructions for the agent; installing it does not install project dependencies.

## Build a scene or work with live map data

Clone [vim3d-sf-starter](https://github.com/san-francisco-data/vim3d-sf-starter) and open it as your agent's workspace. The following six skills are already checked in under [`.agents/skills/`](https://github.com/san-francisco-data/vim3d-sf-starter/tree/main/.agents/skills):

| Skill | Use it for |
| --- | --- |
| [`sf-scenes`](https://github.com/san-francisco-data/vim3d-sf-starter/blob/main/.agents/skills/sf-scenes/SKILL.md) | Choosing a starter recipe, editing its config and graph, and checking the result. |
| [`sf-geodata`](https://github.com/san-francisco-data/vim3d-sf-starter/blob/main/.agents/skills/sf-geodata/SKILL.md) | Finding verified SF dataset IDs and fields, querying a small area, and crediting sources. |
| [`vim3d-scenes`](https://github.com/san-francisco-data/vim3d-sf-starter/blob/main/.agents/skills/vim3d-scenes/SKILL.md) | Vim3D scene syntax, cameras, lighting, animation, and checks. |
| [`vim3d-channel-expressions`](https://github.com/san-francisco-data/vim3d-sf-starter/blob/main/.agents/skills/vim3d-channel-expressions/SKILL.md) | Driving parameters with `expr`, `$F`/`$T`, `ch()`/`chf()`/`cht()`, `/ch` channels, audio and plugin channels, and point expressions. |
| [`vim3d-public-data`](https://github.com/san-francisco-data/vim3d-sf-starter/blob/main/.agents/skills/vim3d-public-data/SKILL.md) | Choosing public-data readers and bounding requests and caches to the view. |
| [`vim3d-city-gis`](https://github.com/san-francisco-data/vim3d-sf-starter/blob/main/.agents/skills/vim3d-city-gis/SKILL.md) | Projecting and rendering geospatial layers, terrain, and buildings together. |

The channel expressions skill summarizes the [Vim3D specification](https://github.com/pyramation/vim3d/blob/master/docs/SPEC.md), which is the normative reference. In the [local geographic frame](https://github.com/pyramation/vim3d/blob/master/docs/SPEC.md#coordinate-system-and-units), 1 scene unit = 1 meter, +X is east, +Y is up, and −Z is north. District recipes and compiled scenes are Flow-Based Programming graphs; read the [`fbp` skill](https://github.com/constructive-io/fbp/blob/main/.agents/skills/fbp/SKILL.md) before editing graph structure.

- **Codex, Cursor, or [Devin CLI](https://docs.devin.ai/cli/extensibility/skills/overview):** Use the checked-in `.agents/skills/` directly. Name the skills you want in your prompt.
- **[Claude Code](https://code.claude.com/docs/en/skills):** From the starter checkout, copy the whole skill set to its project skill directory so the skills can still link to each other:

  ```sh
  mkdir -p .claude/skills
  cp -R .agents/skills/. .claude/skills/
  ```

- **Devin web or any agent without project skill discovery:** Select or clone the starter, then tell the agent to read `.agents/skills/sf-scenes/SKILL.md` and `.agents/skills/sf-geodata/SKILL.md` and follow their companion links. If the agent cannot see the checkout, attach the relevant files or paste their contents.

## Work on PostgreSQL modules or tests

Browse the [`sf-rag-utils` skill source](https://github.com/san-francisco-data/sf-rag-utils/tree/main/skills). Start with [`pgpm-cli`](https://github.com/san-francisco-data/sf-rag-utils/blob/main/skills/pgpm-cli/SKILL.md) for local commands, [`pgpm-changes`](https://github.com/san-francisco-data/sf-rag-utils/blob/main/skills/pgpm-changes/SKILL.md) for deploy/revert/verify migrations, and [`pgpm-testing`](https://github.com/san-francisco-data/sf-rag-utils/blob/main/skills/pgpm-testing/SKILL.md) for isolated database tests.

From the root of the workspace where you want the skills, use the [Skills CLI](https://github.com/vercel-labs/skills) with Node.js/npm:

```sh
npx --yes skills add san-francisco-data/sf-rag-utils --list
npx --yes skills add san-francisco-data/sf-rag-utils --skill pgpm-cli pgpm-changes pgpm-testing --agent codex --yes
```

The first command lists discoverable skills without installing them. Replace `codex` with `claude-code`, `cursor`, or `devin` for the corresponding agent. You can also give an agent the three linked files directly. Use the [workspace README](https://github.com/san-francisco-data/sf-rag-utils#quick-start) to set up its dependencies and local PostgreSQL.

## Starter prompts

**Build a scene without live data**

> In vim3d-sf-starter, read the sf-scenes skill. Run `pnpm install --frozen-lockfile`, then `pnpm scene --list` and `pnpm scene alamo-square --offline`. Tell me where the scene was generated and which live layers were skipped.

**Animate with a channel expression**

> In vim3d-sf-starter, read vim3d-scenes and vim3d-channel-expressions. Add a sphere to a small scene, drive its height from a `/ch` ramp channel with `expr` and `ch()`, clamp it with `range`, then compile and evaluate the scene and report any diagnostics.

**Investigate a DataSF layer**

> In vim3d-sf-starter, read sf-geodata and vim3d-public-data. Check the DataSF metadata for the building footprints source and make one small request for the Alamo Square test bounding box. Report the geometry field, stable ID, height field, and attribution. Don't download the full dataset or commit the response.

**Orient in a database workspace**

> In sf-rag-utils, read pgpm-cli, pgpm-changes, and pgpm-testing. Identify the package that owns the schema, show where to put deploy/revert/verify files, and tell me which commands run that package's tests against local PostgreSQL. Don't deploy to a shared database.

## Data and scene gotchas

- **Query for the view.** Check the DataSF view's metadata for the actual geometry and ID fields. Bound Socrata geometry requests with the current WGS84 bounding box and paginate in a stable order; `intersects` returns whole features, not clipped shapes. The starter uses scalar longitude/latitude filters for street trees. Its neighborhood overview intentionally uses the citywide endpoint.
- **Commit references, not downloads.** Keep source URLs, query logic, recipes, and attribution in Git, not fetched datasets, tiles, or generated scenes. Check [source terms and credits](https://github.com/san-francisco-data/vim3d-sf-starter/blob/main/ATTRIBUTION.md) before reusing data.
- **Choose the right check.** `--offline` skips all network sources, while `--flat` only skips elevation and still fetches vector layers. With dependencies installed, run `pnpm build`, `pnpm check`, and `pnpm test` from the starter root for network-free checks. Rendering needs Chrome or Chromium; keep `dist/materials/` with any scene you move.
