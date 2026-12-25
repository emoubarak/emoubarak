# El Mahdi Moubarak

Software & AI engineer: SaaS products, LLM features and browser agents, shipped to production since 2019. Co-founder & CTO of [Piktechs](https://piktechs.com), a B2B SaaS in production that I build alone, and of [Amazzool](https://amazzool.com/en/), a marketplace app for Sudan and its diaspora.

## Open source

- [browser-agents](https://github.com/emoubarak/browser-agents): persistent, logged-in browser profiles driven by any coding agent or a built-in autopilot; a login, captcha or final click pauses the task and hands the live page to your phone.
- [account-state-check](https://github.com/emoubarak/account-state-check): browser-agent QA where an agent signs in as a given kind of account and a SQL query on the database decides pass or fail.
- [hindsight](https://github.com/emoubarak/hindsight): memory for coding agents: search past sessions by meaning and turn repeated corrections into rules.
- [skill-router](https://github.com/emoubarak/skill-router): makes a coding agent load the skills a prompt needs; 57% to 84% of needed skills loaded on held-out prompts in Claude Code.
- [polymarket-updown-lab](https://github.com/emoubarak/polymarket-updown-lab): paper-trading research on prediction markets, tested out of sample; it found no edge after fees, and publishes the method.
- [strata-flash-next-rtx3080-20gb](https://github.com/emoubarak/strata-flash-next-rtx3080-20gb): a 180B mixture-of-experts model on one RTX 3080, with dated, reproducible benchmarks.

## Tools I run on my own machine

Built for my own machine, which runs nearly all of them straight from these repositories; my accounts and data stay in a private one. Each tool installs alone, and those that call a language model take the one you name. [saddlery](https://github.com/emoubarak/saddlery) holds the convention they share and an optional installer.

- [routines](https://github.com/emoubarak/routines): scheduled AI tasks on systemd timers, with a page to read the runs and approve drafts before anything is published.
- [issue-triage](https://github.com/emoubarak/issue-triage): open GitHub issues checked against the current code by the model you choose; an optional loop fixes the simple ones, with a test that must fail without the fix and a second model as reviewer.
- [social-drafts](https://github.com/emoubarak/social-drafts): a week of LinkedIn posts per account, checked against its tone rules, scheduled on Buffer only after approval.
- [camera-studio](https://github.com/emoubarak/camera-studio): a browser recording studio with a loop station and an Android phone camera in OBS.
- [voice-browser](https://github.com/emoubarak/voice-browser): a Chromium side panel that carries out spoken or typed commands in the browser you are signed in to.
- [signal-bot](https://github.com/emoubarak/signal-bot): a language model in Signal groups that summarizes, transcribes, searches and sets reminders, with an admin page.
- [phone-remote](https://github.com/emoubarak/phone-remote): Android phones driven from a browser tab, H.264 decoded with WebCodecs.
- [hubdeck](https://github.com/emoubarak/hubdeck): one window for my self-hosted web apps, with a page that shows what needs me now.
- [agentdesk](https://github.com/emoubarak/agentdesk): GitHub issues, a calendar and coding agent terminals in one page, from a computer or a phone.
- [pocket-systemctl](https://github.com/emoubarak/pocket-systemctl): start, stop and read the logs of systemd units and podman stacks from a phone.
- [local-inference](https://github.com/emoubarak/local-inference): one GPU shared between local language models and other jobs, with a page showing what runs on it.
- [model-router](https://github.com/emoubarak/model-router): sends each task to the right model by rules you write, whatever the models.
- [mobile-shot](https://github.com/emoubarak/mobile-shot): screenshots and checks of a web page as a phone sees it, from the command line.
- [agent-sweep](https://github.com/emoubarak/agent-sweep): clears the browsers and temp files that coding agents leave behind on a Linux machine.
- [project-inventory](https://github.com/emoubarak/project-inventory): one page per project, with where it runs, its renewal dates and what needs fixing.
- [content-board](https://github.com/emoubarak/content-board): what is scheduled, what is online and how it performs, across projects and accounts.
- [mashup](https://github.com/emoubarak/mashup): one song's vocals on another's beat, matched in tempo and key.
- [satisfying-physics](https://github.com/emoubarak/satisfying-physics): physics-simulation videos with a sound on every hit, computed from code.
- [sunshine-gnome-virtual-display](https://github.com/emoubarak/sunshine-gnome-virtual-display): a virtual screen for game and desktop streaming on GNOME Wayland.
- [prompter](https://github.com/emoubarak/prompter) and [guitar-tuner](https://github.com/emoubarak/guitar-tuner): a teleprompter and a tuner for the Linux desktop.

The code of Piktechs and Amazzool is private; [moubarak.dev/portfolio](https://moubarak.dev/portfolio) describes what I built there.

## How I work

I build with AI agents and keep the controls next to them: a task is done when I have seen it work on the product, an AI feature starts with its threat model, and an agent runs alone only with an end condition, a budget and a way to check its own work. The rules and the tools behind them: [moubarak.dev/harness](https://moubarak.dev/harness).

CV and case studies: [moubarak.dev](https://moubarak.dev) · [LinkedIn](https://linkedin.com/in/el-mahdi-moubarak)
