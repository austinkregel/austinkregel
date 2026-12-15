### 👋 Hello! I'm Austin.

<img align='right'  src="https://github-readme-stats.vercel.app/api?username=austinkregel&show_icons=true&theme=dark" width="380">

My favorite type of projects to work on are internal automations and tooling. I also like tackling complex problems, I've got a lot of experience refactoring old code, and writing metric-based reporting systems 📓👀

🌱 Lately I've been branching out well past PHP: most of my recent projects are in Rust, Elixir/Phoenix, or Go. I've also gotten deep into reverse engineering (pointing Ghidra and a debugger at a 2008 game's executable 😅), and into building tooling that makes AI coding agents prove what they claim instead of guessing.

🏗️ I spent the first 3 years of my career building a glorified excel sheet for tracking RMA requests, now I work in the automotive industry helping automate dynamic ad creation for an internal team. Watching that team swing from 5 devs, to 12, to 3, back to 11, down to 1, and back up to 3 has made me care a lot about maintainability and managing complexity in large code bases.

🏠 Outside of work, I love to tinker with microelectronics, hydroponics, home automation, and tracking my own data. I've used Arduino, Particle Photon, ESP32, and ESP01 devices as well as custom circuit design through [EasyEDA](https://easyeda.com/). These days my homelab gets a lot of attention too, and I keep building the tools that run it. I also built a [finance tracking tool](https://github.com/austinkregel/finance) that uses the [Plaid API](https://plaid.com/) to fetch transactions, and issue webhook notifications.

💬 Ask me about... anything? :D My inbox is open please use `github@kregel.email` to contact me... No soliciting, I don't want to buy your services, but if you need help with one of my projects or want to chat, please send me an email. I will not respond to requests to "partner" on things, that usually comes across as wanting me to buy your service but making me do work too, and that doesn't interest me. 

### Tech I've used
<p align="center">
  <img alt="Docker" src="https://img.shields.io/badge/-Docker-46a2f1?style=flat-square&logo=docker&logoColor=white" />
  <img alt="IntelliJ IDEA" src="https://img.shields.io/badge/-IntelliJ%20IDEA-000?style=flat-square&logo=intellij%20idea" />
  <img alt="Git" src="https://img.shields.io/badge/-Git-F05032?style=flat-square&logo=git&logoColor=white" />
  <img alt="MySQL" src="https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" />
  <img alt="Redis" src="https://img.shields.io/badge/-Redis-DC382D?style=flat-square&logo=redis&logoColor=white" />
  <img alt="Arduino" src="https://img.shields.io/badge/-Arduino-00979D?style=flat-square&logo=arduino&logoColor=white" />
  <img alt="GitHub Actions" src="https://img.shields.io/badge/-GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white" />
  <img alt="Ubuntu" src="https://img.shields.io/badge/-Ubuntu-F05032?style=flat-square&logo=ubuntu&logoColor=white" />
  <img alt="PHP" src="https://img.shields.io/badge/-PHP-8892BF?style=flat-square&logo=php&logoColor=white" />
  <img alt="Laravel" src="https://img.shields.io/badge/-Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white" />
  <img alt="Rust" src="https://img.shields.io/badge/-Rust-000000?style=flat-square&logo=rust&logoColor=white" />
  <img alt="Go" src="https://img.shields.io/badge/-Go-00ADD8?style=flat-square&logo=go&logoColor=white" />
  <img alt="Elixir" src="https://img.shields.io/badge/-Elixir-4B275F?style=flat-square&logo=elixir&logoColor=white" />
  <img alt="Phoenix" src="https://img.shields.io/badge/-Phoenix-FD4F00?style=flat-square&logo=phoenixframework&logoColor=white" />
  <img alt="TypeScript" src="https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
  <img alt="Vue.js" src="https://img.shields.io/badge/-Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white" />
  <img alt="Tauri" src="https://img.shields.io/badge/-Tauri-24C8D8?style=flat-square&logo=tauri&logoColor=white" />
  <img alt="Lua" src="https://img.shields.io/badge/-Lua-2C2D72?style=flat-square&logo=lua&logoColor=white" />
  <img alt="PostgreSQL" src="https://img.shields.io/badge/-PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
</p>

### What I'm working on now
 - **Mercenaries 2: World in Flames restoration**. I run [Mercenaries-Fan-Build](https://github.com/Mercenaries-Fan-Build), where I reverse engineer, fix, and mod Pandemic Studios' 2008 game, with mods shared on [mercs.ink](https://mercs.ink).
   - [notes-on-the-released-game](https://github.com/Mercenaries-Fan-Build/notes-on-the-released-game) research notes, open specifications for the game's file formats, and a from-scratch 64-bit Rust/`wgpu` reimplementation of the engine.
   - [mercs2-wad-simulator](https://github.com/Mercenaries-Fan-Build/mercs2-wad-simulator) a Rust workspace for WAD analysis, asset extraction, and Xbox-to-PC conversion; home of `qm` (the Quartermaster), which lints and builds mod packages.
   - [mercs2-modkit](https://github.com/Mercenaries-Fan-Build/mercs2-modkit) a Tauri + Vue desktop mod manager that detects conflicts and assembles validated patch files.
   - [multiplayer-restored](https://github.com/Mercenaries-Fan-Build/multiplayer-restored) and [multiplayer-server](https://github.com/Mercenaries-Fan-Build/multiplayer-server) bring back online co-op, which EA shut down, against a self-hostable server.
   - Building on [loganw234/Mercenaries2](https://github.com/loganw234/Mercenaries2) and [loganw234/mercs2-lua-essentials](https://github.com/loganw234/mercs2-lua-essentials).
 - **Homelab tooling**
   - [Homelab-in-a-Box](https://github.com/austinkregel/homelab-in-a-box) one container that stands up the rest of your homelab: Traefik with a wildcard certificate, plus a web UI to deploy, route, and back up apps. Elixir, Phoenix LiveView, and the Docker Engine API.
   - [compute-agent](https://github.com/austinkregel/compute-agent) and [compute-agent-server](https://github.com/austinkregel/compute-agent-server) a small Go agent (telemetry, remote shell, SSH key sync) and the control plane it reports to.
   - [rebase](https://github.com/austinkregel/rebase) a thin-client IDE (Vue + Tauri) for the machines running compute-agent, heavily inspired by the now defunct [koding](https://www.koding.com/) 😢 It comes with [rebase-indexer](https://github.com/austinkregel/rebase-indexer), which builds an offline LanceDB semantic code index using Ollama.
   - [Sunday](https://github.com/austinkregel/Sunday) a Buildroot-based thin-client OS that lists my machines and opens a terminal, desktop, or game-streaming session to the one I pick.
 - **AI and developer tooling**
   - [stackmap](https://github.com/austinkregel/claude-stackmap) a Claude Code plugin that gives agents deterministic code lookups, notes that go stale when their code changes, and guard hooks that fail closed.
   - [corpus_mcp](https://github.com/austinkregel/corpus_mcp) an MCP server for searching docs, Ghidra decompilation, and Lua, built to make reverse engineering a little easier.
   - [Crucible](https://github.com/austinkregel/crucible) a VS Code extension that orchestrates paid and open models to cut down on LLM spend.
   - [Database Explorer](https://github.com/austinkregel/vscode-database-explorer) a DataGrip-inspired database browser for VS Code, and [Local Media Player](https://github.com/austinkregel/vscode-music-player), a VS Code music player backed by a Go daemon with native OS media controls.
 - **Everything else**
   - [minecraft-colony-sim](https://github.com/austinkregel/minecraft-colony-sim) a Rust swarm of Minecraft bots that self-organize into a colony and evolve over generations through a genetic algorithm.
   - [Simplex](https://github.com/austinkregel/plex-desktop-client) a native GTK4 + GStreamer Plex desktop client written in Rust.
   - [Laradarr](https://github.com/austinkregel/laradarr) imports Radarr and Sonarr libraries along with Trakt watch history.
   - [Frostbreak](https://frostbreak.market) a self-hostable marketplace for WinterCMS plugins and themes. [Open sourced on GitHub](https://github.com/austinkregel/frostbreak)
   - [elixir-chatbot](https://github.com/austinkregel/elixir-chatbot) an experimental Phoenix LiveView chatbot built on classical NLP (no LLMs).
   - [Pluteus](https://github.com/austinkregel/pluteus-media) a self-hosted media system for one household (music, video, ebooks, photos, documents, home recordings), with catalog, preservation, and playback in one Elixir/Phoenix app and a catalog modelled on the IFLA Library Reference Model. 🚧 Under heavy construction.
   - [diagnostic-probe](https://github.com/austinkregel/diagnostic-probe) a tool that explains what's wrong with a computer.

### Loosely maintained side projects
 - [aut.hair](https://aut.hair) an OAuth server that uses Laravel Passport and Socialite to enable a light central authentication portal. [Open sourced on GitHub](https://github.com/austinkregel/aut.hair)
 - [Lazy.Build](https://lazy.build) is an open source [collection of scripts](https://github.com/Lazy-Build/scripts) meant to be run on a newly installed operating system for convenience.
 - [Helpful Information](https://github.com/helpful-information) intended to be a collection of websites to provide quick and easy access to various information.
   - [Crisis.tools](https://crisis.tools) a woefully incomplete list of information useful when someone is in crisis, [open source on GitHub](https://github.com/helpful-information/crisis.tools)
   - [Learning.cheap](https://learning.cheap) an incomplete list of video and online resources for learning general information
   - [Learn.support](https://learn.support) intended to be a project index
 - [Laravel Flight](https://github.com/austinkregel/laravel-flight) the easiest way to secure Laravel applications without needing to write any additional code. Run migrations, add a few `env` variables, and grab some OAuth2 credentials from your favorite provider, and you can secure your apps; even if it's just a Horizon queue.
 - [Michigan Cannabis Club](https://michigancannabis.club) a consumer information hub for cannabis related alerts in Michigan. [Open sourced](https://github.com/austinkregel/cannabis-consumer-information), it scans the Michigan website for newly released recalls and sends alerts to anyone who reported having purchased an infected product; assuming the MRA lists all of the infected products.
 - [ChangeLager](https://github.com/austinkregel/changelager) a project to automate the building of release logs for projects that use logical git commits.
 - [Laravel Nova Failed Jobs Tool](https://github.com/austinkregel/nova-failed-jobs-tool) and the non-Laravel specific package it's based on [php-exception-probe](https://github.com/austinkregel/php-exception-probe). The Nova package provides an interface to rerun failed jobs, and to inspect the exception from Nova with code context. `php-exception-probe` is how the interface gets the code context from the exceptions produced by the failed jobs.
 - [Spork](https://github.com/austinkregel/spork) a personal everything project that allows me to test ideas and experiment with configurations, servers, coordinating external services, code generation and dynamic editing, and so much more. 🚧🔨 This app is under frequent and heavy construction...

