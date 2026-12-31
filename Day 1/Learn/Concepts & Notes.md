# DevOPs

## What is DevOps?

***"DevOps is a mix of cultural habits, practices, and tools that brings software development (Dev) and IT operations (Ops) together so teams can ship updates faster and keep apps running reliably."***


### How the DevOps Loop Works?

Most teams picture DevOps as an infinity loop because feedback from live users feeds right back into the next round of work:

* Plan & Code: Break features into small tasks, track them (e.g., Jira), and collaborate in version control (e.g., Git, GitHub, GitLab).
* Build & Test: Automatically compile code and run unit, integration, and security checks early to catch bugs before release.
* Release & Deploy: Use CI/CD pipelines to push smaller, safer updates—sometimes with strategies like canary or blue-green rollouts.
* Operate & Monitor: Watch logs, metrics, and uptime in production (e.g., Prometheus, Grafana, Datadog), then tune future plans based on what breaks or slows down.

### 2 Way install applications
1) Manual
2) Command line Interface (CLI)

## What is Command line Interface(CLI)?

***"A CLI (Command-Line Interface) is a text-based way to interact with a computer or software by typing commands into a terminal, console, or shell instead of clicking buttons in a GUI (Graphical User Interface). You type a command, hit Enter, and read the text output—which makes repetitive tasks, scripting, and remote work much faster once you know the syntax."***


### How It Works

* Prompt & Shell: A shell (like bash, zsh, PowerShell, or cmd) listens for input at a prompt (for example, user@machine:~$ ), parses what you type, runs the program, and prints results or error codes.
* Anatomy of a Command: Most commands follow a pattern like command subcommand --flag argument—for instance, git commit -m "fix bug" or docker ps.
* Composability: Tools are often designed to chain together with pipes (|), redirects (>, >>), and environment variables so you can filter logs or automate multi-step jobs.
