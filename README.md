# Photo Culler

![portability](https://github.com/jayanma29-bit/photo_culler_v2/actions/workflows/portability.yml/badge.svg)
![Python](https://img.shields.io/badge/python-3.10%20%7C%203.12%20%7C%203.14-blue)
![License: MIT](https://img.shields.io/badge/license-MIT-green)

Photo Culler is a command-line tool that sorts a folder of photographs into three groups: photographs worth keeping, photographs of low quality, and redundant near-duplicates. It combines an AI model (Google Gemini) with perceptual image hashing.

## Contents

- [Overview](#overview)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [Output](#output)
- [Evaluation](#evaluation)
- [Privacy and Safety](#privacy-and-safety)
- [Troubleshooting](#troubleshooting)
- [Project Structure](#project-structure)
- [Planned Work](#planned-work)
- [Results](#results)
- [License](#license)

## Overview

After a trip or an event, a photographer often has hundreds of images, including blurred frames, poorly exposed frames, and many near-identical burst shots. Photo Culler performs the first pass of sorting automatically in three stages.

1. **AI judging.** Gemini examines each photograph and rates sharpness, exposure, composition, and subject clarity. It returns a keep or reject decision, a score from 1 to 10, and a one-sentence reason.
2. **Duplicate detection.** Among the photographs marked "keep", a *perceptual hash* (a short numerical fingerprint of an image's appearance) identifies near-identical shots. Only the highest-scoring photograph in each group is kept.
3. **Sorted copies and a report.** Photographs are copied into `kept` and `rejected` folders, and `report.csv` records the reason for every decision.

**The original photographs are never modified.** The tool reads the input folder and writes copies to a separate output folder.

Judgments are saved in `results.json`. Rerunning on the same photographs is therefore free and instant, and an interrupted run resumes where it stopped. A photograph that fails is reported as an `ERROR` line and skipped; it does not stop the run.

## Requirements

| Requirement | Details |
|---|---|
| Operating system | Windows, macOS, or Linux, with an internet connection |
| Python | Version 3.10 or newer |
| Gemini API key | Free, from [aistudio.google.com/apikey](https://aistudio.google.com/apikey) (a Google account is required). Limits and pricing vary by country; consult Google's current terms. |
| Photographs | A folder of `.jpg`, `.jpeg`, `.png`, `.webp`, or `.heic` files |
| Git | Optional; a ZIP download is also available |

Setup takes approximately 10 minutes.

## Installation

All commands are typed into a **terminal**, a text window in which commands are entered.

- **Windows:** click Start, type `PowerShell`, and press Enter.
- **macOS:** press Command + Space, type `Terminal`, and press Enter.
- **Linux:** open the Terminal application.

On macOS and Linux, use `python3` wherever this document shows `python`.

### Step 1. Check that Python is installed

```
python --version
```

*Expected output:* `Python 3.10.x` or higher (for example, `Python 3.12.4`).

If the terminal reports that `python` is not recognized, install Python from [python.org/downloads](https://www.python.org/downloads/). On Windows, select **Add python.exe to PATH** in the installer. Then close the terminal, open a new one, and repeat this step.

### Step 2. Download the project

**Option A: Git.** Run:

```
git clone https://github.com/jayanma29-bit/photo_culler_v2.git
cd photo_culler_v2
```

*Expected output:* a line beginning `Cloning into 'photo_culler_v2'`. The project is created inside whichever folder the terminal is currently in (usually your user folder).

**Option B: ZIP.** On the repository page, click **Code**, then **Download ZIP**. Unzip the file. In the terminal, move into the unzipped folder with `cd` followed by its path. The folder name may end in `-main`.

To confirm that you are in the correct folder, list its contents with `dir` (Windows) or `ls` (macOS and Linux). The list should include `src` and `requirements.txt`.

### Step 3. Create a virtual environment and install dependencies

A *virtual environment* is an isolated copy of Python for this project, so its packages do not interfere with other software on the computer.

**Windows:**

```
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

**macOS / Linux:**

```
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

*Expected output:* after activation, the terminal prompt begins with `(.venv)`. The installation ends with a line beginning `Successfully installed`.

### Step 4. Add the API key

1. Open [aistudio.google.com/apikey](https://aistudio.google.com/apikey), sign in, create a key, and copy it.
2. In the project folder, create a settings file named `.env` from the provided template.

**Windows:**
```
Copy-Item .env.example .env
notepad .env
```

**macOS / Linux:**
```
cp .env.example .env
nano .env
```

3. On the first line, replace `your_key_here` with your key, with no quotes and no spaces around `=`. The lines beginning with `#` are optional comments and may stay:

```
GEMINI_API_KEY=AIza...
```

4. Save and close the file (in `nano`, press Control + O, Enter, then Control + X).

The `.env` file holds a secret. Never share it.

After this step, the project folder contains the following. Names beginning with a dot are hidden by default; list them with `ls -a` (macOS and Linux) or `dir -Force` (PowerShell).

```
photo_culler_v2/
├── .github/             automated testing settings
├── src/                 program code (main.py, judge.py, ...)
├── tests/               automated tests
├── sample_photos/       example photographs
├── .venv/               virtual environment (Step 3)
├── .env                 your API key (Step 4)
├── .env.example         template for .env
├── .gitignore
├── requirements.txt
├── LICENSE
└── README.md
```

### Step 5. Test with the sample photographs

```
python -m src.main --input sample_photos
```

*Expected output:* a line `Found N photos in sample_photos`, then one line per photograph, ending with a summary of the form `Done. kept=12 low_rated=5 duplicates=3 errors=0 cached=20` (the numbers depend on the photographs) and a line stating where the sorted photographs and report were written. A new `output` folder is created, containing `kept/`, `rejected/`, and `report.csv`.

## Usage

### First run on your own photographs

```
python -m src.main --input "C:\Users\you\Pictures\Trip" --output "C:\Users\you\Desktop\culled"
```

Replace `you` with your Windows user name, or substitute any folder path. On macOS and Linux, paths take the form `/Users/you/Pictures/Trip`. Place the path in quotation marks if it contains spaces. Adding `--dry-run` prints every decision without creating the sorted folders or the report, which is useful as a preview. New judgments are still saved to `results.json`.

### Later sessions

Each time you sort a new batch, repeat these four steps.

1. Open a terminal and move into the project folder, for example `cd "C:\Users\you\Desktop\photo_culler_v2"`.
2. Activate the environment (the prompt should begin with `(.venv)`).
   - Windows: `.\.venv\Scripts\Activate.ps1`
   - macOS / Linux: `source .venv/bin/activate`
3. Run the program. **Always include `--input`.** Without it, the program processes the sample photographs again.
4. Open the output folder.

Two cautions apply to every run. First, `kept/` and `rejected/` are rebuilt each time, so copy your results elsewhere or use a new `--output` folder for each batch. Second, for a different photograph folder, add `--results results_name.json` so that old and new judgments are not mixed.

### Options

| Option | Meaning |
|---|---|
| `--input PATH` | Folder containing the photographs (default `sample_photos`). Subfolders are not scanned. |
| `--output PATH` | Folder for sorted copies and the report (default `output`) |
| `--dry-run` | Print decisions; create no sorted folders or report. New photographs still use API calls, and their judgments are still saved to `results.json`. |
| `--threshold N` | Largest hash difference at which two photographs count as duplicates (default 6). A lower value groups fewer photographs (only near-identical shots); a higher value groups more. |
| `--rejudge` | Ignore saved judgments and query the AI again |
| `--results PATH` | Judgment cache file (default `results.json`) |

## Output

```
output/
  kept/                 the best photographs
  rejected/low_rated/   blurred, dark, or poorly composed
  rejected/duplicates/  acceptable, but a better copy is in kept/
  report.csv            filename, status, score, reason, duplicate_of
```

If the final summary shows `errors` above 0, some photographs failed. Rerun the same command; only those photographs are retried.

## Evaluation

The tool can measure how closely its decisions agree with yours.

1. Run `python -m src.evaluate --template`. This creates `labels.csv`.
2. Open `labels.csv` and enter `1` (you would keep the photograph) or `0` (you would not) in the `keep` column for each row.
3. Run `python -m src.evaluate`.

The report gives three measures. *Accuracy* is the share of photographs on which the tool and you agree. *Keep precision* is the share of the tool's kept photographs that you also would keep. *Keep recall* is the share of the photographs you would keep that the tool also kept.

## Privacy and Safety

- Input folders are only read, never changed. The tool refuses to delete folders it did not create.
- Photographs are resized to 1024 px and **sent to Google's Gemini API** for judging. Use only photographs you are comfortable sharing with a third party.
- The API key is stored only in `.env`. Never paste it into code, chats, or screenshots. If it is exposed, delete it in Google AI Studio and create a new one.
- `.gitignore` excludes `.env`, `results.json`, `labels.csv`, `output/`, `test_photos/`, and `source_photos/`. The files `results.json` and `labels.csv` contain your filenames, so do not publish them if those are private. Photographs you wish to share belong in `sample_photos/`.

## Troubleshooting

| Problem | Fix |
|---|---|
| `ModuleNotFoundError` | The environment is not active. Activate it (Step 3) and run `pip install -r requirements.txt`. |
| `No module named src` | The terminal is not in the project folder. Use `cd` to enter the folder containing `src/`. |
| PowerShell reports that running scripts is disabled | Run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`, answer `Y`, and activate again. |
| `GEMINI_API_KEY is not set` | Create `.env` (Step 4) and run from the project folder. On Windows, confirm the file is not named `.env.txt` with `Get-ChildItem -Force .env*`. |
| `GEMINI_API_KEY was rejected` | Check `.env` for typos, quotation marks, or extra spaces, and confirm the key is active in Google AI Studio. |
| `Model '...' was not found` | Run `python -m src.list_models`, then set `GEMINI_MODEL=<model>` in `.env`. |
| `Input folder not found` | The `--input` path does not exist. Use `sample_photos` or your own path, in quotation marks if it has spaces. |
| `Found 0 photos` | Check the path and file types. Subfolders are not scanned. |
| `ERROR` lines mentioning 429 or quota | A rate limit was reached. Wait and rerun; finished photographs are cached. |
| `ERROR ... cannot identify image file` | The file is corrupt or not an image. It is skipped. |
| `Refusing to overwrite ...` | Choose a different `--output` folder. |
| `PermissionError` on `report.csv` | Close the file in Excel and rerun. |
| `Failed building wheel for pillow-heif` | No HEIC package exists for your Python version. Remove that line from `requirements.txt`; all other features still work. |

If the problem persists, open a GitHub issue stating your operating system, the output of `python --version`, the command you ran, and the last 10 lines of output. Never include your API key.

## Project Structure

| File | Purpose |
|---|---|
| `src/main.py` | Command-line program: judges photographs, groups duplicates, writes sorted copies and the report |
| `src/judge.py` | Gemini API call, prompt, retries, and error messages |
| `src/evaluate.py` | Compares the AI's decisions with your own labels |
| `src/list_models.py` | Lists the Gemini models available to your key |
| `sample_photos/` | Example photographs |
| `tests/` | Automated tests (a fake judge; no API key needed). Run with `pip install pytest`, then `python -m pytest -q`. |
| `.github/workflows/portability.yml` | Continuous testing on Windows, macOS, and Linux |

## Planned Work

None of the following is implemented.

- Distinct exit codes and a summary of failed photographs
- A local web interface with a thumbnail gallery and manual overrides
- Parallel judging, a progress bar, and a cost estimate before any API calls
- Detection of closed eyes and user-defined criteria
- Recursive scanning of subfolders and an HTML report

## Results

*(Complete this section before publishing.)*

| Measure | Value |
|---|---|
| Photographs tested | |
| Accuracy | |
| Keep precision | |
| Keep recall | |

## License

MIT. See `LICENSE`.
