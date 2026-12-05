# CBCS Unit 6: Advanced PowerShell & Automation Wiki

An offline study wiki for CBCS Unit 6 (Advanced PowerShell and Automation). It uses the same theme as the Unit 4 and Unit 5 wikis but runs on its own: everything it needs (assets, datasets, pages) is inside this folder.

## Getting started

Open `unit6/index.html` in a browser. Then open PowerShell 7 (`pwsh`) **inside the `unit6` folder** so the `datasets/` paths in the examples work:

```powershell
cd unit6
Import-Csv datasets/new_users.csv | Group-Object Department
```

## Study path

1. **Before you start** (`prereqs/`): six pages covering what the unit assumes:
   Unit 5 recap, lab setup/admin rights/`-WhatIf`, building objects & splatting, CSV/JSON/XML basics, how Windows runs things (process, service, task, registry, event log, CIM), and networks/domains/credentials.
2. **Topics** (`notes/`): 20 short pages, each with a real-world scenario:
   modules, advanced functions & validation, file handling, CSV, JSON, XML, menus & prompts, GUI scripting, processes, services, registry, system monitoring, logs, background jobs, scheduled tasks, remoting, local users, Active Directory, automation scripts and deployment.
3. **Labs** (`labs/`): 10 step-by-step labs that build on each other, ending with a deployment project (backup, verify, rollback, schedule).
4. **Revise** (`reference/`): a one-page cheat sheet and the practice files.

## Layout

```
unit6/
├── index.html      # home page and study path
├── prereqs/        # P1–P6 prerequisites
├── notes/          # t01–t20 topics
├── labs/           # lab01–lab10
├── reference/      # cheat sheet, practice files
├── datasets/       # new_users.csv, leavers.txt, servers.csv, monitor.json,
│                   # inventory.xml, app.log, deploy.json, release/
├── datasets.zip    # all of datasets/ in one download (linked from home + practice files)
└── assets/         # style.css, app.js (nav, theme, PowerShell/JSON/XML highlighting)
```

## Requirements

- PowerShell 7. The data, file, menu, job, log-parsing, automation and deployment topics run on Windows, Linux or macOS.
- Services, registry, CIM monitoring, GUI (Windows Forms), scheduled tasks, local users and remoting need **Windows**, preferably a VM where you are an administrator.
- Active Directory (topic 18, Lab 9 Part B) needs a lab domain controller (e.g. a Windows Server evaluation VM) and the RSAT ActiveDirectory module.
- Labs write only to `out/`, `reports/`, `logs/` and `servers/`, never to `datasets/`. Lab objects use a `lab` prefix for easy clean-up.

## Updating the practice files

After changing anything in `datasets/`, rebuild the download zip from the `unit6` folder:

```bash
rm -f datasets.zip && zip -rX datasets.zip datasets -x '*.DS_Store'
```

## Adding a page

1. Copy `notes/t09-processes.html` (topic page) or `labs/lab06-log-analyser.html` (lab page).
2. Set `data-root="../"` and a unique `data-page` id on `<body>`.
3. Add the page to the `NAV` list in `assets/app.js` and add a card to `index.html`.
