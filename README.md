# Photo Culler

![portability](https://github.com/jayanma29-bit/photo_culler_v2/actions/workflows/portability.yml/badge.svg)
![Python](https://img.shields.io/badge/python-3.10%20%7C%203.12%20%7C%203.14-blue)
![License: MIT](https://img.shields.io/badge/license-MIT-green)

Photo Culler is a command-line tool that sorts a folder of photos into the ones worth keeping, the ones that aren't, and the extra copies. It uses Google's Gemini AI to judge each photo and image hashing to catch near-duplicates.

## Contents

- [How it works](#how-it-works)
- [What you need](#what-you-need)
- [Setup](#setup)
- [Using it](#using-it)
- [Output](#output)
- [Measuring accuracy](#measuring-accuracy)
- [Privacy](#privacy)
- [Troubleshooting](#troubleshooting)
- [Project files](#project-files)
- [Ideas for later](#ideas-for-later)
- [Results](#results)
- [License](#license)

## How it works

1. **AI judging.** Gemini looks at each photo and rates sharpness, exposure, composition, and how clear the subject is. For each one it gives a keep or reject decision, a score from 1 to 10, and a one-sentence reason.
2. **Duplicate detection.** Among the photos Gemini wanted to keep, a perceptual hash (a short fingerprint based on how an image looks) finds near-identical shots. Only the highest-scoring photo in each group stays.
3. **Sorted copies and a report.** Your photos are copied into a `kept` folder and a `rejected` folder, and `report.csv` explains every decision.

Your original photos are never changed. The tool only reads your input folder and writes copies somewhere else.

Judgments are saved in `results.json`, so running the same photos again is free and instant, and a run that gets interrupted picks up where it stopped. If one photo fails, it prints an `ERROR` line and the run keeps going.

## What you need

- Windows, macOS, or Linux, and an internet connection
- Python 3.10 or newer
- A free Gemini API key from [aistudio.google.com/apikey](https://aistudio.google.com/apikey). You need a Google account, and limits and pricing vary by country, so check Google's current terms.
- A folder of photos (`.jpg`, `.jpeg`, `.png`, `.webp`, or `.heic`)
- Git, which is optional. You can download a ZIP instead.

Setup takes about 10 minutes.

## Setup

Everything below is typed into a terminal, which is a window where you type commands.

- Windows: click Start, type `PowerShell`, and press Enter.
- macOS: press Command + Space, type `Terminal`, and press Enter.
- Linux: open the Terminal app.

On macOS and Linux, use `python3` anywhere this guide says `python`.

### 1. Check Python

```
python --version
```

You should see `Python 3.10.x` or higher, for example `Python 3.12.4`.

If the terminal says `python` isn't recognized, install Python from [python.org/downloads](https://www.python.org/downloads/). On Windows, tick **Add python.exe to PATH** in the installer. Then close the terminal, open a new one, and try again.

### 2. Download the project

With Git:

```
git clone https://github.com/jayanma29-bit/photo_culler_v2.git
cd photo_culler_v2
```

You should see a line starting with `Cloning into 'photo_culler_v2'`. The project is created in whatever folder your terminal is currently in, usually your user folder.

Without Git: on the GitHub page, click **Code**, then **Download ZIP**, and unzip it. In the terminal, use `cd` followed by the path of the unzipped folder. The folder name may end in `-main`.

To check you're in the right place, list the folder with `dir` (Windows) or `ls` (macOS and Linux). You should see `src` and `requirements.txt`.

### 3. Create a virtual environment and install

A virtual environment is a separate copy of Python just for this project, so its packages don't clash with anything else on your computer.

Windows:

```
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

macOS and Linux:

```
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

After activating, your prompt should start with `(.venv)`. The install ends with a line starting `Successfully installed`.

### 4. Add your API key

First, go to [aistudio.google.com/apikey](https://aistudio.google.com/apikey), sign in, create a key, and copy it.

Next, make your own settings file called `.env` from the template.

Windows:

```
Copy-Item .env.example .env
notepad .env
```

macOS and Linux:

```
cp .env.example .env
nano .env
```

On the first line, replace `your_key_here` with your key. No quotes, and no spaces around the `=`:

```
GEMINI_API_KEY=AIza...
```

The lines starting with `#` are optional notes and can stay. Save and close the file. (In `nano`, press Control + O, then Enter, then Control + X.) The `.env` file holds your secret key, so never share it.

Your folder should now look like this. Names that start with a dot are hidden by default. Use `ls -a` on macOS and Linux, or `dir -Force` in PowerShell, to see them.

```
photo_culler_v2/
├── .github/             automated testing settings
├── src/                 the program (main.py, judge.py, ...)
├── tests/               automated tests
├── sample_photos/       example photos
├── .venv/               virtual environment (step 3)
├── .env                 your API key (step 4)
├── .env.example         template for .env
├── .gitignore
├── requirements.txt
├── LICENSE
└── README.md
```

### 5. Try the sample photos

```
python -m src.main --input sample_photos
```

You should see `Found N photos in sample_photos`, then one line per photo, then a summary like `Done. kept=12 low_rated=5 duplicates=3 errors=0 cached=20` (your numbers will differ). The last line tells you where the sorted photos and report went. A new `output` folder appears with `kept/`, `rejected/`, and `report.csv` inside.

## Using it

### Your own photos

```
python -m src.main --input "C:\Users\you\Pictures\Trip" --output "C:\Users\you\Desktop\culled"
```

Replace `you` with your Windows user name, or use any folder path. On macOS and Linux a path looks like `/Users/you/Pictures/Trip`. Put the path in quotes if it has spaces.

If you'd like a preview first, add `--dry-run`. It prints every decision but doesn't create the sorted folders or the report. New judgments are still saved to `results.json`.

### Next time

Each time you want to sort a new batch:

1. Open a terminal and go to the project folder, for example `cd "C:\Users\you\Desktop\photo_culler_v2"`.
2. Activate the environment. Windows: `.\.venv\Scripts\Activate.ps1`. macOS and Linux: `source .venv/bin/activate`. Your prompt should start with `(.venv)`.
3. Run the program. Always include `--input`. Without it, the program runs on the sample photos again.
4. Open your output folder.

Two things to watch. Every run rebuilds `kept/` and `rejected/` in the output folder, so copy your results out first or use a new `--output` folder each time. And if you switch to a different photo folder, add `--results results_name.json` so the old and new judgments don't get mixed.

### Options

| Option | What it does |
|---|---|
| `--input PATH` | Folder with your photos (default `sample_photos`). Subfolders are not scanned. |
| `--output PATH` | Where the sorted copies and report go (default `output`) |
| `--dry-run` | Print decisions without creating folders or a report. New photos still use API calls, and their judgments are still saved to `results.json`. |
| `--threshold N` | How different two photos can be and still count as duplicates (default 6). Lower groups fewer photos, so only near-identical shots. Higher groups more. |
| `--rejudge` | Ignore saved judgments and ask the AI again |
| `--results PATH` | Where judgments are saved (default `results.json`) |

## Output

```
output/
  kept/                 the best photos
  rejected/low_rated/   blurry, dark, or badly composed
  rejected/duplicates/  fine, but a better copy is in kept/
  report.csv            filename, status, score, reason, duplicate_of
```

If the summary shows `errors` above 0, some photos failed. Run the same command again and only those get retried.

## Measuring accuracy

You can check how often the AI agrees with you.

1. Run `python -m src.evaluate --template`. This creates `labels.csv`.
2. Open `labels.csv` and fill in the `keep` column for each photo: `1` if you would keep it, `0` if you wouldn't.
3. Run `python -m src.evaluate`.

You get three numbers. Accuracy is how often you and the tool agree. Keep precision is how many of the photos the tool kept are ones you'd keep too. Keep recall is how many of the photos you'd keep the tool also kept.

## Privacy

- Your input folder is only read, never changed. The tool won't delete folders it didn't create.
- Photos are resized to 1024 px and sent to Google's Gemini API for judging. Only use photos you're comfortable sharing with a third party.
- Your API key stays in `.env`. Never paste it into code, chats, or screenshots. If it leaks, delete it in Google AI Studio and make a new one.
- `.gitignore` keeps `.env`, `results.json`, `labels.csv`, `output/`, `test_photos/`, and `source_photos/` out of git. `results.json` and `labels.csv` contain your filenames, so don't publish them if those are private. Photos you want to share go in `sample_photos/`.

## Troubleshooting

| Problem | Fix |
|---|---|
| `ModuleNotFoundError` | The environment isn't active. Activate it (step 3) and run `pip install -r requirements.txt`. |
| `No module named src` | You're not in the project folder. Use `cd` to go to the folder that contains `src/`. |
| PowerShell says running scripts is disabled | Run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`, answer `Y`, and activate again. |
| `GEMINI_API_KEY is not set` | Create `.env` (step 4) and run from the project folder. On Windows, make sure the file isn't named `.env.txt` by running `Get-ChildItem -Force .env*`. |
| `GEMINI_API_KEY was rejected` | Check `.env` for typos, quotes, or extra spaces, and make sure the key is active in Google AI Studio. |
| `Model '...' was not found` | Run `python -m src.list_models`, then set `GEMINI_MODEL=<model>` in `.env`. |
| `Input folder not found` | The `--input` path doesn't exist. Use `sample_photos` or your own path, in quotes if it has spaces. |
| `Found 0 photos` | Check the path and file types. Subfolders aren't scanned. |
| `ERROR` lines mentioning 429 or quota | You hit a rate limit. Wait and run it again. Finished photos are saved. |
| `ERROR ... cannot identify image file` | The file is corrupt or isn't an image. It gets skipped. |
| `Refusing to overwrite ...` | Pick a different `--output` folder. |
| `PermissionError` on `report.csv` | Close the file in Excel and run again. |
| `Failed building wheel for pillow-heif` | There's no HEIC package for your Python version yet. Delete that line from `requirements.txt`. Everything else still works. |

Still stuck? Open a GitHub issue with your operating system, the output of `python --version`, the command you ran, and the last 10 lines of output. Never include your API key.

## Project files

| File | What it does |
|---|---|
| `src/main.py` | The command-line program. Judges photos, groups duplicates, writes the sorted copies and report. |
| `src/judge.py` | The Gemini API call, the prompt, retries, and error messages |
| `src/evaluate.py` | Compares the AI's decisions with your own labels |
| `src/list_models.py` | Lists the Gemini models your key can use |
| `sample_photos/` | Example photos to try first |
| `tests/` | Automated tests that use a fake judge, so no API key is needed. Run them with `pip install pytest`, then `python -m pytest -q`. |
| `.github/workflows/portability.yml` | Runs the tests on Windows, macOS, and Linux |

## Ideas for later

Nothing here is built yet.

- Clearer exit codes and a summary of which photos failed
- A local web page with a thumbnail gallery and manual overrides
- Parallel judging, a progress bar, and a cost estimate before any API calls
- Closed-eye detection and custom criteria
- Scanning subfolders and an HTML report

## Results

TBD

| Measure | Value |
|---|---|
| Photos tested | |
| Accuracy | |
| Keep precision | |
| Keep recall | |

## License

MIT. See `LICENSE`.
