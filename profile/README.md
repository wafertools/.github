<picture>
  <source media="(prefers-color-scheme: dark)" srcset="icon-dark.png">
  <img src="icon-light.png" width="72" alt="wafertools">
</picture>

# wafertools

Tools for reviewing semiconductor wafer test data: rendering wafer maps, computing yield
and spatial statistics, and browsing STDF/ATDF/CSV/JSON/Parquet test results.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="cover-dark.png">
  <img src="cover-light.png" alt="Three wafer maps coloured by leakage, between bin-share and box-plot charts grouped by process corner">
</picture>

**📣 [What's New](https://wafertools.github.io/whats-new/)** — a curated, plain-language
timeline of new capabilities across the projects.

## Which one do you want?

**Want to look at wafer data? → [tsmap](https://github.com/wafertools/tsmap)**

A finished, free, MIT-licensed application. Open STDF, ATDF, CSV, JSON or Parquet (plus
`.gz`/`.bz2`/`.zip`) and get interactive yield maps, parametric heat maps, findings, a chart
suite, lot galleries and exportable reports — no code, no account, no upload. Native
installers for Linux, macOS and Windows, and a no-install browser build where files are
still parsed entirely on your own machine. **Most people want this one.**
[Open in the browser](https://wafertools.github.io/tsmap/app/) · [Releases](https://github.com/wafertools/tsmap/releases) · [Docs](https://wafertools.github.io/tsmap/)

**Building an application? → [wafermap](https://github.com/wafertools/wafermap)** — `@wafertools/wafermap` on npm

The rendering and analysis library tsmap is built on. Interactive wafer map visualisation
and yield analysis: hard bins, soft bins, test values, retests, edge exclusion, reticle
overlays, spatial statistics, failure clustering and lot-level trend analysis — pure ES
modules, no runtime dependencies, no server required. Two calls render a working map.

Reach for it when you need wafer maps *inside* your own application, a data source tsmap
doesn't read, or behaviour it doesn't offer — you can always start with tsmap and
integrate later.
[Docs](https://wafertools.github.io/wafermap/) · [Quick Start](https://wafertools.github.io/wafermap/quickstart/) · [npm](https://www.npmjs.com/package/@wafertools/wafermap)

**Have an STDF or ATDF file to check or repair? → [stdf-tools](https://github.com/wafertools/stdf-tools)**

Inspects a file, repairs incomplete or invalid ones with a report of every problem, converts
between STDF and ATDF, exports CSV tables, and splits or merges lots. A browser page where
files stay on your computer, a desktop app and a command line program.
[Open in the browser](https://wafertools.github.io/stdf-tools/) · [Releases](https://github.com/wafertools/stdf-tools/releases) · [User guide](https://wafertools.github.io/stdf-tools/help.html)

## Why these exist

All three are written by **Paul Robins**, who has spent over 30 years building test data
analysis software: wafer map and chart viewers, and the platforms they were built on.
A lot of that work leaned on free software, and these projects are some of it going back
the other way. All are MIT licensed.
[More →](https://wafertools.github.io/)

## Support

The projects are free, open-source and MIT-licensed, and will stay that way. If they save
you time, you can support them through [GitHub Sponsors](https://github.com/sponsors/wafertools)
or [Ko-fi](https://ko-fi.com/wafertools). If your company relies on them, please consider
sponsoring them monthly: [how to support wafertools](https://wafertools.github.io/support/).
Bug reports and sample files help just as much.

[![sponsor on GitHub](https://img.shields.io/badge/sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/wafertools)
[![support on Ko-fi](https://img.shields.io/badge/support-Ko--fi-ff5e5b?logo=ko-fi&logoColor=white)](https://ko-fi.com/wafertools)

## Community

Questions or ideas? Use [GitHub
Discussions](https://github.com/wafertools/.github/discussions) — open to anyone using
these projects.
