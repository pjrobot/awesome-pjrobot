<p align="center">
  <img src="assets/icon.png" width="160" alt="">
</p>

<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: light)"
            srcset="assets/title-light.svg">
    <img src="assets/title-dark.svg"
         height="48" alt="awesome-pjrobot">
  </picture>
</h1>

A curated list of software and tools I use and recommend.

---

## Contents

- [AI](#ai)
- [Desktop](#desktop)
- [Development](#development)
  - [Editors](#editors)
  - [Languages & Runtimes](#languages--runtimes)
  - [Package & Project Tooling](#package--project-tooling)
  - [Web & App Frameworks](#web--app-frameworks)
  - [Testing & Code Quality](#testing--code-quality)
  - [Git & CI](#git--ci)
- [Gaming](#gaming)
- [Home Automation](#home-automation)
- [Infrastructure](#infrastructure)
  - [Hosting & Virtualisation](#hosting--virtualisation)
  - [Networking](#networking)
  - [Configuration & IaC](#configuration--iac)
  - [Databases](#databases)
  - [Monitoring & Dashboards](#monitoring--dashboards)
  - [Storage & Backup](#storage--backup)
- [Media](#media)
  - [Photo](#photo)
  - [Video](#video)
  - [Music](#music)
  - [Media Server & Downloads](#media-server--downloads)
- [Productivity](#productivity)
- [Security & Privacy](#security--privacy)

---

## AI

- [ChatGPT](https://chatgpt.com/) — AI assistant by OpenAI for writing, research, analysis, and image generation. Available on the web and as desktop and mobile apps; free tier with paid plans for higher limits and newer models.
- [Claude](https://claude.ai/) — AI assistant by Anthropic. Capable across writing, coding, analysis, and reasoning, with a large context window and a focus on being helpful, harmless, and honest.
- [Claude Code](https://claude.com/product/claude-code) — Agentic coding tool by Anthropic. Reads your codebase, edits files, runs terminal commands, and integrates with Git and GitHub to handle full development tasks from natural language instructions. Available as a CLI and in VS Code, JetBrains, and the browser.
- [Codex](https://openai.com/codex/) — Agentic coding tool by OpenAI. Works on a codebase from natural language instructions — reading, editing, running commands, and proposing changes — from a CLI, IDE extension, desktop app, or the cloud.
- [Hermes Agent](https://hermes-agent.nousresearch.com/) — Open-source AI assistant by Nous Research with persistent memory and multi-platform support (Telegram, Discord, Slack, WhatsApp, Signal, and more). Handles automation, task delegation via subagents, and web browsing. MIT licensed with optional paid tiers for additional model credits.
- [Honcho](https://github.com/plastic-labs/honcho) — Open-source memory and user-modelling service by Plastic Labs for AI agents. Stores conversations and builds an evolving representation of each user that agents can query, giving them long-term, personalised context. Self-hosted via Docker or available as a managed service.
- [LiteLLM](https://www.litellm.ai/) — Free, open-source LLM gateway that puts 100+ model providers — OpenAI, Anthropic, Ollama, and more — behind one OpenAI-compatible API. Adds routing, fallbacks, virtual keys, and spend tracking, so apps can switch models without code changes. Self-hosted via Docker.
- [Ollama](https://ollama.com/) — Free, open-source tool for running large language models locally. Provides a simple CLI and API for pulling, running, and serving models like Llama, Mistral, and Gemma on your own hardware, with no cloud dependency or data leaving your machine.
- [Speaches](https://speaches.ai/) — Free, open-source, OpenAI API-compatible server for speech-to-text and text-to-speech, self-hosted via Docker. Uses faster-whisper for transcription and Piper/Kokoro for speech synthesis, with streaming support, voice activity detection, and dynamic model loading. Works as a drop-in with existing OpenAI-compatible tooling.

---

## Desktop

- [Alacritty](https://alacritty.org/) — Free, open-source, GPU-accelerated terminal emulator written in Rust. Fast, minimal, and configured with a single TOML file; pairs well with a multiplexer or a tiling setup.
- [CachyOS](https://cachyos.org/) — Arch-based Linux distribution tuned for performance, with packages built for modern CPU instruction sets, the BORE scheduler, and a friendly installer. Ships a gaming meta-package (Proton, Wine, Steam, Lutris) and sensible desktop defaults.
- [Firefox](https://www.mozilla.org/firefox/) — Free, open-source web browser by Mozilla. Independent Gecko engine, strong tracking protection, containers, and a large extension ecosystem.
- [fish](https://fishshell.com/) — Friendly interactive shell with autosuggestions, syntax highlighting, and tab completions that work out of the box. Clean scripting language and web-based configuration; no plugins needed for a good experience.
- [KDE Plasma](https://kde.org/plasma-desktop/) — Free, open-source Linux desktop environment. Highly customisable, fast, and feature-rich, with Wayland support, KRDP remote desktop, and a large suite of KDE applications.
- [OpenRGB](https://openrgb.org/) — Free, open-source RGB lighting control that works across manufacturers. Replaces vendor bloatware with a single app for motherboards, RAM, GPUs, peripherals, and more, on Windows and Linux.
- [Remmina](https://remmina.org/) — Free, open-source remote desktop client for Linux. Supports RDP, VNC, SSH, and SPICE with saved connection profiles and a tabbed interface.

---

## Development

### Editors

- [code-server](https://coder.com/) — Free, open-source tool that runs VS Code on a remote server, accessible through the browser. Lets you code from any device with a consistent environment, keeping compute, dependencies, and files off your local machine. Self-hosted via Docker or binary install.
- [VS Code](https://code.visualstudio.com/) — Free, open-source code editor by Microsoft. Supports 80+ languages with intelligent completions, an integrated terminal, debugger, and Git. Highly extensible via a large marketplace of extensions and MCP servers.
- [Zed](https://zed.dev/) — Free, open-source code editor written in Rust, built for speed. GPU-rendered UI, built-in real-time collaboration, and native AI assistance with support for multiple model providers.

### Languages & Runtimes

- [Node.js](https://nodejs.org/) — Free, open-source JavaScript runtime built on V8. Runs JavaScript and TypeScript on servers and in tooling, with a huge package ecosystem via npm.
- [Python](https://www.python.org/) — Free, open-source general-purpose programming language known for its readable syntax and vast ecosystem. Widely used for web development, machine learning, scientific computing, automation, and scripting.
- [Rust](https://www.rust-lang.org/) — Free, open-source systems programming language focused on performance, reliability, and memory safety without a garbage collector. Its ownership model eliminates whole classes of bugs at compile time, making it well-suited for CLI tools, networking, WebAssembly, and embedded systems.
- [TypeScript](https://www.typescriptlang.org/) — Free, open-source superset of JavaScript by Microsoft that adds static type checking. Catches errors at compile time, improves editor tooling, and compiles to standard JavaScript that runs anywhere.

### Package & Project Tooling

- [Copier](https://copier.readthedocs.io/) — Free, open-source project templating tool. Generates new projects from a template and, unlike most scaffolders, can merge later template changes into projects already generated from it.
- [mise](https://mise.jdx.dev/) — Free, open-source polyglot tool version manager and task runner. Installs and switches Node, Python, Rust, and hundreds of other tools per project from a single config file; a fast replacement for asdf, nvm, and pyenv.
- [pnpm](https://pnpm.io/) — Free, open-source JavaScript package manager. Uses a content-addressable store and strict, symlinked `node_modules` to save disk space and prevent phantom dependencies, with first-class monorepo workspace support.
- [Turborepo](https://turborepo.com/) — Free, open-source build system for JavaScript and TypeScript monorepos by Vercel. Runs tasks in dependency order with local and remote caching, so unchanged packages are never rebuilt.
- [uv](https://docs.astral.sh/uv/) — Free, open-source Python package and project manager by Astral, written in Rust. Replaces pip, pip-tools, pipx, virtualenv, and pyenv with one tool that is 10–100× faster.

### Web & App Frameworks

- [Better Auth](https://www.better-auth.com/) — Free, open-source, framework-agnostic authentication library for TypeScript. Handles email/password, OAuth, sessions, two-factor, and organisations, storing everything in your own database via adapters such as Drizzle.
- [Drizzle ORM](https://orm.drizzle.team/) — Free, open-source, lightweight TypeScript ORM. Schema is plain TypeScript, queries read like SQL, and drizzle-kit generates readable SQL migrations. Works with Postgres, MySQL, and SQLite.
- [Expo](https://expo.dev/) — Free, open-source framework and platform for building React Native apps for iOS, Android, and the web. File-based routing, a large SDK of native modules, and cloud build and update services.
- [MapLibre GL JS](https://maplibre.org/) — Free, open-source library for interactive, GPU-accelerated vector maps in the browser. A community fork of Mapbox GL JS, usable with any tile source and no vendor lock-in.
- [Next.js](https://nextjs.org/) — Free, open-source React framework by Vercel for building full-stack web applications. Provides file-system routing, server and client rendering, server actions, and built-in optimisations for images, fonts, and scripts.
- [React](https://react.dev/) — Free, open-source JavaScript library by Meta for building user interfaces from reusable components. Uses JSX, hooks for state management, and supports both client and server rendering.
- [shadcn/ui](https://ui.shadcn.com/) — Free, open-source collection of accessible React components built on Radix and Tailwind CSS. Rather than a dependency, components are copied into your project, so you own and can freely change the code.
- [Tailwind CSS](https://tailwindcss.com/) — Free, open-source utility-first CSS framework. Style directly in markup with composable classes, driven by design tokens defined in CSS, and ship only the styles you use.
- [TanStack Query](https://tanstack.com/query) — Free, open-source data-fetching and caching library for React and other frameworks. Handles caching, background refetching, optimistic updates, and pagination of server state with very little code.
- [Tauri](https://tauri.app/) — Free, open-source framework for building small, fast, secure desktop and mobile apps with a web frontend and a Rust backend. Uses the system webview instead of bundling a browser, so apps are a fraction of Electron's size.
- [three.js](https://threejs.org/) — Free, open-source JavaScript 3D library that makes WebGL (and WebGPU) approachable. Scenes, cameras, materials, lighting, and loaders for building 3D graphics and interactive experiences in the browser.
- [tRPC](https://trpc.io/) — Free, open-source library for end-to-end typesafe APIs in TypeScript. Call server procedures from the client with full type inference and no schemas or code generation, with first-class TanStack Query integration.
- [Zod](https://zod.dev/) — Free, open-source TypeScript-first schema validation library. Declare a schema once and get both runtime validation and a static type, ideal for parsing input, environment variables, and API payloads.

### Testing & Code Quality

- [ansible-lint](https://ansible.readthedocs.io/projects/lint/) — Free, open-source linter for Ansible playbooks, roles, and collections. Checks for deprecated syntax, risky practices, and style issues, with auto-fixes for many rules.
- [Bats](https://github.com/bats-core/bats-core) — Free, open-source testing framework for Bash and POSIX shell scripts. Tests are plain shell functions with TAP-compliant output, making shell scripts as testable as any other code.
- [Biome](https://biomejs.dev/) — Free, open-source, Rust-based formatter and linter for JavaScript, TypeScript, JSON, and CSS. One fast tool and one config file in place of Prettier and ESLint.
- [dependency-cruiser](https://github.com/sverweij/dependency-cruiser) — Free, open-source tool to validate and visualise dependencies in JavaScript and TypeScript projects. Enforces architecture rules — no cycles, no reaching across layers — and fails CI when they are broken.
- [Playwright](https://playwright.dev/) — Free, open-source end-to-end testing framework by Microsoft. Drives Chromium, Firefox, and WebKit with one API, with auto-waiting, tracing, and parallel runs for reliable browser tests.
- [ShellCheck](https://www.shellcheck.net/) — Free, open-source static analysis tool for shell scripts. Catches quoting bugs, portability problems, and common pitfalls with clear explanations for each warning.
- [Vitest](https://vitest.dev/) — Free, open-source, Vite-powered unit testing framework. Jest-compatible API, native TypeScript and ESM support, and very fast watch mode.
- [yamllint](https://yamllint.readthedocs.io/) — Free, open-source linter for YAML files. Checks syntax validity as well as cosmetic issues like indentation, line length, and duplicate keys.

### Git & CI

- [Forgejo](https://forgejo.org/) — Free, open-source, self-hosted Git forge with issues, pull requests, packages, and a GitHub Actions-compatible CI system (Forgejo Actions). Lightweight, community-governed, and developed under Codeberg e.V.
- [GitButler](https://gitbutler.com/) — Git client built around virtual branches: work on several branches at once in one working directory, and move changes between them by dragging. Desktop app and CLI; source available.
- [prek](https://prek.j178.dev/) — Free, open-source, Rust-based drop-in replacement for pre-commit. Runs the same `.pre-commit-config.yaml` hooks as a single binary with no Python dependency, and is faster, with parallel hook installation and shared toolchains.
- [Renovate](https://docs.renovatebot.com/) — Free, open-source dependency update bot by Mend. Opens pull requests to keep packages, Docker images, CI actions, and lock files current, across GitHub, GitLab, Forgejo, and more, with fine-grained grouping and automerge rules.

---

## Gaming

- [DOSBox Staging](https://www.dosbox-staging.org/) — Free, open-source, modernised fork of the DOSBox emulator for running classic DOS games. Adds better audio and video emulation, shaders, and sensible defaults on top of the original.
- [GOG Galaxy](https://www.gog.com/galaxy) — Game launcher from GOG, the DRM-free game store. Manages your GOG library, and can integrate libraries from other platforms into one view.
- [Heroic Games Launcher](https://heroicgameslauncher.com/) — Free, open-source launcher for Epic Games, GOG, and Amazon Prime Gaming libraries on Linux, Windows, and macOS. Runs Windows games on Linux through Wine and Proton.
- [Lutris](https://lutris.net/) — Free, open-source game manager for Linux. Installs and runs games from many sources — Windows titles via Wine, emulators, and native ports — using community-maintained install scripts.
- [Steam](https://store.steampowered.com/) — Valve's PC gaming platform and store. Proton makes a large share of Windows games playable on Linux, alongside cloud saves, workshop mods, and Remote Play.

---

## Home Automation

- [Eclipse Mosquitto](https://mosquitto.org/) — Free, open-source, lightweight MQTT message broker. The standard backbone for connecting sensors, devices, and home automation services.
- [ESPHome](https://esphome.io/) — Free, open-source system for building custom firmware for ESP32 and ESP8266 microcontrollers from simple YAML. Integrates natively with Home Assistant, with over-the-air updates.
- [Home Assistant](https://www.home-assistant.io/) — Free, open-source home automation platform that puts local control and privacy first. Integrates thousands of devices and services, with powerful automations, dashboards, and voice control. Self-hosted.
- [Node-RED](https://nodered.org/) — Free, open-source, flow-based programming tool for wiring together devices, APIs, and services. A browser-based editor of drag-and-drop nodes makes complex automations easy to build and read.
- [Zigbee2MQTT](https://www.zigbee2mqtt.io/) — Free, open-source bridge that lets you use Zigbee devices without the vendor's hub. Supports thousands of devices from many brands and exposes them over MQTT to Home Assistant and other software.

---

## Infrastructure

### Hosting & Virtualisation

- [Cloudflare Workers](https://workers.cloudflare.com/) — Serverless platform that runs code and serves static assets on Cloudflare's global edge network. Fast cold starts and a generous free tier; a good fit for static and lightly dynamic sites.
- [Docker](https://www.docker.com/) — Platform for building and running applications in containers. Packages an app with its dependencies into an image that runs the same everywhere; Docker Compose describes multi-container stacks in one file.
- [Dockge](https://github.com/louislam/dockge) — Free, open-source, self-hosted manager for Docker Compose stacks. Create, edit, start, and update stacks from a reactive web UI while keeping the compose files on disk. By the author of Uptime Kuma.
- [Proxmox](https://www.proxmox.com/en/) — Open-source virtualisation platform for running VMs and containers with a web-based management interface. Supports clustering, high availability, and built-in backup. Free to use; enterprise support subscriptions available.
- [Raspberry Pi](https://www.raspberrypi.com/) — Affordable, UK-designed single-board computers and microcontrollers built for makers, hobbyists, and embedded applications. A popular foundation for homelabs, self-hosted services, automation projects, and classroom computing.
- [TrueNAS](https://www.truenas.com/) — Open-source storage operating system built on OpenZFS. Provides data integrity, snapshots, replication, and SMB/NFS shares, plus a catalogue of Docker-based apps. TrueNAS Community Edition is free.
- [Vercel](https://vercel.com/) — Cloud platform for deploying and scaling web applications. Offers instant global deployments, serverless functions, and tight integration with Git workflows. Generous free tier for personal projects; paid plans for teams and production workloads.

### Networking

- [Caddy](https://caddyserver.com/) — Free, open-source web server and reverse proxy written in Go, with automatic HTTPS. Obtains and renews TLS certificates on its own, and is configured with a short, readable Caddyfile.
- [Porkbun](https://porkbun.com/) — Affordable domain registrar with 500+ TLDs and free WHOIS privacy, SSL certificates, and email forwarding included with every domain. Competitive pricing with no upsells for standard privacy and security features.
- [Tailscale](https://tailscale.com/) — Zero-config mesh VPN built on WireGuard. Connects all your devices and servers into a private network that works across NAT and firewalls, with identity-based access control. Free for personal use.

### Configuration & IaC

- [Ansible](https://docs.ansible.com/) — Free, open-source IT automation platform by Red Hat. Uses agentless, human-readable playbooks to provision servers, configure systems, and manage infrastructure at any scale — from a homelab to large deployments.
- [chezmoi](https://www.chezmoi.io/) — Free, open-source dotfile manager. Keeps your home directory config in a Git repo, with templates for per-machine differences, password-manager integration for secrets, and support for Linux, macOS, and Windows.
- [OpenTofu](https://opentofu.org/) — Free, open-source infrastructure-as-code tool and community fork of Terraform, stewarded by the Linux Foundation. Declares cloud and on-prem resources in HCL, and works with the existing Terraform provider ecosystem.

### Databases

- [MariaDB](https://mariadb.org/) — Free, open-source relational database, a community-developed fork of MySQL. Drop-in compatible with MySQL clients and widely supported by self-hosted applications.
- [pgvector](https://github.com/pgvector/pgvector) — Free, open-source vector similarity search extension for Postgres. Store embeddings next to the rest of your data and query them with exact or approximate nearest-neighbour indexes.
- [PostGIS](https://postgis.net/) — Free, open-source spatial extension for Postgres. Adds geometry and geography types, spatial indexes, and hundreds of functions for location queries and GIS analysis.
- [PostgreSQL](https://www.postgresql.org/) — Free, open-source, advanced relational database. Reliable, standards-compliant, and extensible, with JSON, full-text search, and a rich ecosystem of extensions.
- [Valkey](https://valkey.io/) — Free, open-source, high-performance key-value store, forked from Redis and stewarded by the Linux Foundation. A drop-in replacement for Redis as a cache, queue, or message broker.

### Monitoring & Dashboards

- [AutoKuma](https://github.com/BigBoot/AutoKuma) — Free, open-source tool that creates and manages Uptime Kuma monitors from Docker container labels. Monitors live next to the service they watch and appear or disappear with it.
- [Homepage](https://gethomepage.dev/) — Free, open-source, highly customisable application dashboard with integrations for 100+ services. Displays live stats and status for your self-hosted apps, Docker containers, and system resources behind a fast, YAML-configured interface. Runs via Docker.
- [Network UPS Tools](https://networkupstools.org/) — Free, open-source software for monitoring and managing UPS hardware. Shares UPS status over the network so that every machine on a battery can shut down cleanly during a power cut.
- [PeaNUT](https://github.com/Brandawg93/PeaNUT) — Free, open-source web dashboard for Network UPS Tools. Shows battery charge, load, and runtime for each UPS, with a Homepage widget.
- [Scrutiny](https://github.com/AnalogJ/scrutiny) — Free, open-source hard drive health dashboard built on S.M.A.R.T. data. Tracks drive metrics over time and uses real-world failure rates to warn about drives likely to fail.
- [Uptime Kuma](https://github.com/louislam/uptime-kuma) — Free, open-source, self-hosted monitoring tool. Checks HTTP, TCP, DNS, Docker, and more, with public status pages and notifications to 90+ services.

### Storage & Backup

- [Backblaze](https://www.backblaze.com/) — Cloud storage provider offering B2 object storage and unlimited-data Personal Backup for computers. Simple, low-cost pricing with no minimums and free egress to many CDN and compute partners. Popular as an offsite backup target for NAS and homelab setups.
- [Copyparty](https://github.com/9001/copyparty) — Free, open-source, portable file server in a single Python file. Resumable uploads and downloads over a web UI, WebDAV, FTP, and SMB, with media indexing and thumbnails.
- [rclone](https://rclone.org/) — Free, open-source command-line tool for syncing, copying, and mounting files across 70+ cloud storage providers. Often described as "rsync for cloud storage", with client-side encryption and bandwidth controls.

---

## Media

### Photo

- [darktable](https://www.darktable.org/) — Free, open-source photography application serving as a virtual lighttable and darkroom. Manages raw image libraries and provides non-destructive editing with professional colour management and GPU-accelerated processing. Created for photographers, by photographers.
- [digiKam](https://www.digikam.org/) — Free, open-source digital asset manager for photographers. Organises large photo and video collections with AI-driven tagging, facial recognition, advanced search, batch processing, and raw file support. Part of the KDE project.
- [ExifTool](https://exiftool.org/) — Free, open-source command-line tool and Perl library for reading, writing, and editing metadata in images, video, audio, and documents. Supports EXIF, IPTC, XMP, and maker notes for nearly every camera.
- [GIMP](https://www.gimp.org/) — Free, open-source image editor for photo manipulation, retouching, and graphic design. Supports scripting via Python, Perl, and Scheme, and is extensible through a large library of plugins.
- [Immich](https://immich.app/) — Free, open-source self-hosted photo and video management platform. Provides automatic mobile backup, facial recognition, metadata search, and a Google Photos-like experience without relying on third-party cloud services. Runs via Docker.
- [Rapid Photo Downloader](https://damonlynch.net/rapid/) — Free, open-source Linux tool for importing photos and videos from cameras and storage devices. Downloads from multiple devices simultaneously, generates customisable file and folder names, and automatically backs up media during import.

### Video

- [DaVinci Resolve](https://www.blackmagicdesign.com/uk/products/davinciresolve) — Professional all-in-one post-production application covering video editing, colour grading, visual effects, motion graphics, and audio production in a single tool. The free version is remarkably capable; the Studio licence (one-time purchase) unlocks AI tools, 10-bit output, and advanced effects.
- [OBS Studio](https://obsproject.com/) — Free, open-source video recording and live streaming software. Supports unlimited scenes, multiple capture sources, advanced audio mixing, and Studio Mode for previewing before going live. Extensible via plugins and scripts.
- [Tdarr](https://home.tdarr.io/) — Distributed media transcoding and health-checking system. Automatically converts a video library to your chosen codecs and containers using FFmpeg or HandBrake, spreading the work across CPU and GPU worker nodes. Free tier; paid tier unlocks more workers.

### Music

- [Spotify](https://www.spotify.com/) — Music, podcast, and audiobook streaming service with a large catalogue, personalised recommendations, and apps for nearly every device. Free with ads; Premium removes ads and adds offline listening.

### Media Server & Downloads

- [Autobrr](https://autobrr.com/) — Free, open-source download automation tool that watches indexer IRC announce channels and RSS feeds, and sends matching releases to your download client the moment they appear.
- [Bazarr](https://www.bazarr.media/) — Free, open-source companion to Sonarr and Radarr that finds, downloads, and manages subtitles for your shows and films, in the languages you choose.
- [Cleanuparr](https://github.com/Cleanuparr/Cleanuparr) — Free, open-source tool that keeps download queues clean for Sonarr, Radarr, and qBittorrent. Removes stalled, slow, and unwanted downloads automatically and can trigger a search for a replacement.
- [FlareSolverr](https://github.com/FlareSolverr/FlareSolverr) — Free, open-source proxy server that solves Cloudflare and DDoS-Guard browser challenges with a headless browser, so indexer tools like Prowlarr can reach protected sites.
- [Gluetun](https://github.com/qdm12/gluetun) — Free, open-source, lightweight VPN client container supporting WireGuard and OpenVPN for 60+ providers. Other containers share its network, with a kill switch so their traffic never leaks outside the tunnel.
- [Jellyfin](https://jellyfin.org/) — Free, open-source media server for films, TV, music, and photos. Streams to apps on nearly every device with hardware transcoding — no accounts, tracking, or premium tier.
- [Jellyseerr](https://github.com/fallenbagel/jellyseerr) — Free, open-source media request and discovery app for Jellyfin, Plex, and Emby. Lets household members browse and request films and shows, passing approved requests to Sonarr and Radarr.
- [Prowlarr](https://prowlarr.com/) — Free, open-source indexer manager for the *arr apps. Configure indexers once and sync them to Sonarr, Radarr, and others, with search and history in one place.
- [qBittorrent](https://www.qbittorrent.org/) — Free, open-source BitTorrent client with no ads. Clean desktop and web UIs, RSS downloading, search plugins, and fine-grained queue and bandwidth control.
- [qbit_manage](https://github.com/StuffAnThings/qbit_manage) — Free, open-source tool for automating qBittorrent housekeeping. Tags and categorises torrents, applies share limits, and cleans up orphaned or unregistered data.
- [Radarr](https://radarr.video/) — Free, open-source film collection manager. Monitors for new releases, sends them to your download client, then renames and organises them into your library.
- [Sonarr](https://sonarr.tv/) — Free, open-source TV series collection manager. Tracks shows and episodes, grabs new episodes as they air, and renames and organises them into your library.

---

## Productivity

- [Kaneo](https://kaneo.app/) — Free, open-source, self-hosted project management tool. A clean, fast interface for projects, tasks, and kanban boards, without the bloat of larger tools. Runs via Docker.
- [LibreOffice](https://www.libreoffice.org/) — Free, open-source office suite by The Document Foundation. Writer, Calc, Impress, Draw, and more, with strong Microsoft Office compatibility and the open OpenDocument format.
- [Paperless-ngx](https://docs.paperless-ngx.com/) — Free, open-source document management system that turns paper into a searchable online archive. Scans are OCRed, tagged, and filed automatically using machine learning that learns your conventions. Self-hosted via Docker.
- [SilverBullet](https://silverbullet.md/) — Free, open-source, self-hosted note-taking app and personal knowledge base built on Markdown files. Links, queries, and Lua scripting turn notes into a programmable, browser-based workspace that works offline.
- [Thunderbird](https://www.thunderbird.net/) — Free, open-source email, calendar, and contacts client by MZLA (Mozilla). Handles many accounts in one place with built-in OpenPGP encryption and a large add-on ecosystem.
- [Vikunja](https://vikunja.io/) — Free, open-source, self-hosted to-do and project management app. Organise tasks as lists, kanban boards, Gantt charts, or tables, with labels, reminders, and sharing. Runs via Docker.

---

## Security & Privacy

- [AdGuard](https://adguard.com/en/welcome.html) — Ad blocker and privacy suite that removes ads and trackers system-wide across browsers and apps. Includes browser extensions, desktop and mobile apps, a self-hosted DNS filter (AdGuard Home), and a VPN. Free extensions and limited free tiers; full features require a paid licence.
- [age](https://age-encryption.org/) — Free, open-source, simple and modern file encryption tool and format. Small explicit keys, no config options, and composable with Unix pipes; a straightforward replacement for GPG when you only need to encrypt files.
- [Betterleaks](https://github.com/betterleaks/betterleaks) — Free, open-source secrets scanner from the creator of Gitleaks, and its successor. Scans Git repositories, files, and staged changes for leaked credentials before they are committed, and reads existing Gitleaks configs.
- [Bitwarden](https://bitwarden.com/) — Open-source password manager with apps for every desktop, mobile platform, and browser. End-to-end encrypted vaults, passkeys, secure sharing, and a CLI. Free for individuals; self-hostable, or pair it with Vaultwarden.
- [Cryptomator](https://cryptomator.org/) — Free, open-source client-side encryption for cloud storage. Creates password-protected vaults that encrypt your files and filenames locally before they ever reach Google Drive, Dropbox, OneDrive, or any other cloud provider. Desktop is free; mobile apps are a one-time purchase.
- [Proton VPN](https://protonvpn.com/) — Open-source VPN with a strict no-logs policy, based in Switzerland. Encrypts your traffic and masks your IP across 20,000+ servers in 140+ countries. Free tier available; paid plans unlock all servers and additional Proton services.
- [SOPS](https://getsops.io/) — Free, open-source tool for encrypting secrets in YAML, JSON, ENV, and INI files, a CNCF project. Encrypts only the values, so files stay diffable in Git, using age, PGP, or cloud KMS keys.
- [TruffleHog](https://trufflesecurity.com/) — Free, open-source secrets scanner by Truffle Security. Finds and verifies leaked credentials — API keys, tokens, and passwords — across Git history, repositories, CI/CD pipelines, and cloud storage, with support for 800+ secret types and live validation to cut down on false positives. Available as a CLI and GitHub Action.
- [Vaultwarden](https://github.com/dani-garcia/vaultwarden) — Lightweight, self-hosted Bitwarden-compatible password manager server written in Rust. Supports all official Bitwarden clients and the full feature set — vaults, organisations, MFA, and secure sharing — with far lower resource requirements than the official server. AGPL-3.0 licensed.
