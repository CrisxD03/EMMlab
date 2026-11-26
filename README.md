# EMMlab

EMMlab is a ground-truth laboratory for Exceptional Model Mining (EMM) on path models. You describe a synthetic World where every number is known, the tool generates PISA-like data from it, runs the analysis a researcher would run (a path model plus subgroup discovery), and grades every finding against the truth. The same analysis also runs on real PISA-format data, which has no answer key.

## Requirements

You need four tools:

| Tool | What it is for |
|---|---|
| **Git** | downloads EMMlab |
| **uv** | installs Python 3.12 or newer and every Python library (you do not install Python yourself) |
| **Node.js** 22 or newer | runs the tooling of the web app |
| **pnpm** 10 | installs the web app's libraries |

The installation below gives copy-paste commands for **Windows**, **macOS** and **Linux**. They are safe to run even if a tool is already installed. All libraries come from the lock files (`uv.lock`, `web/pnpm-lock.yaml`), so there is nothing else to install by hand.

## Installation

### Windows 10 and 11

Use **Windows PowerShell**: press the Windows key, type `PowerShell`, press Enter. Run the commands one block at a time.

**Step 1. Install Git, uv and Node.js.**

```powershell
winget install --id Git.Git -e
winget install --id astral-sh.uv -e
winget install --id OpenJS.NodeJS.LTS -e
```

- The first time you use `winget`, it asks you to accept the Microsoft Store source terms. Type `Y` and press Enter.
- The Git and Node installers ask for **administrator permission**. Click **Yes**. This is expected.
- If a tool is already installed, `winget` says so (or upgrades it) and carries on.

**Step 2. Close PowerShell completely and open a new window.** Windows only finds newly installed tools in a new window. If you skip this, the next steps fail with "is not recognized".

**Step 3. Check that the tools are found.**

```powershell
git --version
uv --version
node --version
npm --version
```

Each line should print a version number.

**Step 4. Install pnpm.**

```powershell
npm install -g pnpm@10
pnpm --version
```

If this fails with "running scripts is disabled on this system", see [Common problems](#common-problems) below. It is a one-line fix.

**Step 5. Download EMMlab.** This creates an `EMMlab` folder wherever you are. To put it on your Desktop, run `cd Desktop` first.

```powershell
git clone https://github.com/CrisxD03/EMMlab.git
cd EMMlab
```

**Step 6. Install the libraries and build the web app.** This takes a few minutes the first time.

```powershell
uv sync
pnpm -C web install
pnpm -C web build
```

**Step 7. Start the tool.**

```powershell
uv run lab serve --port 8765
```

Open http://127.0.0.1:8765 in your browser. Press `Ctrl+C` in PowerShell to stop the tool.

**Next time**, you only need steps 5 (`cd EMMlab`) and 7: open PowerShell, go into the `EMMlab` folder, and run the command from step 7.

### macOS

Use **Terminal**: press `Cmd+Space`, type `Terminal`, press Enter. Run the commands one block at a time.

**Step 1. Install Homebrew** (the macOS package manager), if you do not have it. Paste the command from https://brew.sh, which looks like this:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

- It asks for your Mac password (nothing shows while you type) and may install Apple's command line tools, which include **Git** and **make**. This can take several minutes.
- At the end it prints a "Next steps" section with two commands to run. **Run them.** Skipping this is the most common reason `brew` is not found afterwards.

**Step 2. Close Terminal completely and open a new window.**

**Step 3. Install uv and Node.js.**

```bash
brew install uv node
```

If they are already installed, Homebrew says so and carries on.

**Step 4. Install pnpm and check the tools.**

```bash
npm install -g pnpm@10
git --version
uv --version
node --version
pnpm --version
```

Each line should print a version number.

**Step 5. Download EMMlab.** This creates an `EMMlab` folder wherever you are. To put it on your Desktop, run `cd Desktop` first.

```bash
git clone https://github.com/CrisxD03/EMMlab.git
cd EMMlab
```

**Step 6. Install the libraries and build the web app.** This takes a few minutes the first time.

```bash
make sync     # installs Python and web dependencies
```

**Step 7. Start the tool.**

```bash
make serve    # builds the web app and serves it at http://127.0.0.1:8765
```

Open http://127.0.0.1:8765 in your browser. Press `Ctrl+C` in Terminal to stop the tool.

**Next time**, open Terminal, `cd EMMlab`, and run `make serve`.

### Linux

Install Git, `make`, Node.js 22 or newer and [uv](https://docs.astral.sh/uv/getting-started/installation/) with your package manager. Then follow the macOS steps from `npm install -g pnpm@10` (step 4) onward.

## Common problems

**Windows**

| What you see | Why | Fix |
|---|---|---|
| `uv`, `git`, `node`, `npm` or `pnpm` "is not recognized" | The PowerShell window was opened before the install | Close PowerShell completely and open a new window |
| "running scripts is disabled on this system" when running `npm` or `pnpm` | PowerShell blocks scripts by default | Run `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`, type `Y`, then repeat the command. This only affects your own user account: it allows scripts stored on your computer and still requires downloaded scripts to be signed |
| `winget` is not recognized | Older Windows 10 | Install "App Installer" from the Microsoft Store, or install Git, uv and Node.js from their websites |
| A permission prompt appears during install | The installers need administrator rights | Click **Yes** |
| `npm install -g pnpm@10` fails with a permissions error | npm cannot write to its global folder | Open a new PowerShell and retry |
| `pnpm -C web build` fails with a Node version error | Node is too old | `winget upgrade OpenJS.NodeJS.LTS`, open a new PowerShell, check `node --version` |

**macOS**

| What you see | Why | Fix |
|---|---|---|
| `brew: command not found` | The "Next steps" commands from the Homebrew installer were not run, or Terminal was not restarted | Run those two commands (scroll up in the installer output, or see https://brew.sh), then open a new Terminal window |
| `make: command not found` or `git: command not found` | Apple's command line tools are missing | `xcode-select --install` |
| `npm install -g pnpm@10` fails with a permissions error | npm cannot write to its global folder | Run `brew reinstall node`, open a new Terminal and retry |
| `pnpm -C web build` fails with a Node version error | Node is too old | `brew upgrade node`, open a new Terminal, check `node --version` |

**Both**

| What you see | Why | Fix |
|---|---|---|
| `address already in use` on port 8765 | An earlier EMMlab server is still running | Stop it with `Ctrl+C` in its window, or start on another port: `uv run lab serve --port 8766` (and open that port) |
| The page at http://127.0.0.1:8765 shows "Not Found" | The web app was not built | Run `pnpm -C web build`, then restart the tool |
| `Update available` boxes, `npm notice` lines, or `WARN Tarball download average speed` while installing | Information only | Ignore them |

## For developers

On macOS and Linux, `make check` runs ruff, basedpyright, pytest, and the web type-check, lint and tests.

## Command line

| Command | What it does |
|---|---|
| `uv run lab presets` | List the preset Worlds |
| `uv run lab truth <world>` | Equations and the true values of a World |
| `uv run lab run <world>` | One run: generate, analyse, search, grade, HTML report |
| `uv run lab experiment <spec.yaml>` | A replicated experiment with a null World; resumable |
| `uv run lab real <data.yaml> <model.yaml>` | The same analysis on real PISA-format data |
| `uv run lab reproduce <manifest.json>` | Re-execute a stored run or experiment and check the results are identical |

## Layout

| Folder | Contents |
|---|---|
| `src/emmlab/` | The tool: Worlds, data generation, truths, analysis stages, EMM search and quality functions, grading, CLI and server |
| `web/` | The React web app |
| `tests/` | The test suite |
| `examples/` | Example experiment specifications |
| `experiments/` | The experiment setups, scripts and results |
| `scripts/` | The clean-clone smoke test and an offline preview |

## Experiments

Each setup is a YAML file in `experiments/`, run with `uv run python experiments/run_experiments.py <name>`. Results are in `experiments/results/<name>/`. All five share the World in `experiments/dutch_two_twists.yaml`.

| Experiment | Setup and results | Question |
|---|---|---|
| 0 | the null runs inside `exp1a_current` and `exp1b_measures` (`null_runs.csv`) | What does EMM find when nothing is planted? |
| 1 | `exp1a_current` (the `current` quality function), `exp1b_measures` (`ent_z` and `cook`) | How do the number of schools, the size of the planted twist and the quality function change recovery? |
| 2 | `exp2_models` | What if the Researcher's Model is slightly wrong? |
| 3 | `exp3a_skew`, `exp3b_scales` | What if the data are skewed, bounded or counted? |
| 4 | `exp4_published_model` | Could chance alone change a published result? |

Experiment 4 cannot be rerun from this repository alone. Its scripts read the raw PISA 2015 files and the earlier analysis pipeline from a separate checkout; set `HYPGEN_ROOT` to that checkout, then `source experiments/exp4_published_model/env.sh`. The scripts and results are included for reference.

## Platform status

EMMlab was developed on macOS. The installation, the web build and starting the web app were tested on macOS and on a clean Windows laptop. The command-line experiments and the test suite were run on macOS only. On Windows, the `.sh` scripts (`scripts/smoke_clean_clone.sh`, `experiments/exp4_published_model/env.sh`) need WSL or Git Bash, and `scripts/offline_preview.py` may need `npx` available as `npx.cmd`. Please report any problems as an issue.
