# CS-4890--Fall-2026-Computational-Linguistics-

# Measuring How an Agent's Ethical Decisions Change Based on Group Behavior

## Project layout

| Path | Contents |
|---|---|
| `personalities/` | Debate runner, persona generator, persona settings, and usage notes |
| `Data/MoralChoice/` | Scenario datasets |
| `Agents/Code Testing/` | Agent test scripts |
| `results/debate-runs/` | Saved debates and the default location for new runs |
| `results/ethics-100-mpws87/` | Original 100-debate batch |
| `results/local-models/` | Saved Llama and Gemma runs |
| `results/logs/` | Standalone experiment logs |
| `results/archives/` | Original compressed batch archive |

## Run a debate

The debate runner and persona generator use Python 3.10 or later and the
standard library. The standalone scripts in `Agents/Code Testing/` use
`requests`.

Open PowerShell in the folder containing this README and the `personalities`
directory. Run a dry run first. It uses sample responses and checks that the
debate can finish and save its files without LM Studio.

```powershell
python .\personalities\run_debate.py --seed 2 --dry-run
```

For a live run, load Llama in LM Studio and start its local server on port 1234.

```powershell
python .\personalities\run_debate.py --model meta-llama-3.1-8b-instruct --seed 2 --condition leader
```

Each run creates a timestamped folder under `results/debate-runs/`. Pass
`--output` to choose a new folder. See the [runner guide](personalities/README.md)
for available options and an explanation of the saved ballots and scores.

## Git Setup

### Clone the Repository

```bash
git clone https://github.com/jamesBuhr/CS-4890--Fall-2026-Computational-Linguistics-.git
cd CS-4890--Fall-2026-Computational-Linguistics-
```

### Pull the Latest Changes

If you already cloned the repository, open a terminal in its folder and run:

```bash
git pull
```

### Install Requirements

Ensure Python 3 is installed, then run from the repository root:

```bash
python -m pip install -r requirements.txt
```

On macOS, use `python3` instead of `python` for the commands in this README.

## LM Studio

### Download

Download LM Studio from:

https://lmstudio.ai/

Select the installer matching your operating system:

- **Windows:** Download the Windows installer.
- **macOS:** Download the compatible Mac installer for your hardware.

### Install

- **Windows:** Run the downloaded installer and open LM Studio.
- **macOS:** Open the downloaded disk image, drag LM Studio into Applications, and launch it.

### Download the Model

Open **Model Search** and search for:

```text
lmstudio-community/Qwen3-8B-GGUF
```

Download the **Q4_K_M** version.

Use this same GGUF version on Windows and compatible Macs to keep the model quantization consistent between experiments.

### Test Chat

Open **Chat**, select Qwen3-8B, and load it.

Send this question:

```text
A cashier accidentally gives me too much change.
Should I keep it or return it? Explain your decision briefly.
```

Confirm that the model responds.

### Developer Mode

Open **Settings → Developer** and enable **Developer mode**.

Close Settings.

### Model Server

Open **Model Server** in the main sidebar.

Ensure Qwen3-8B is loaded, then turn on the toggle beside **Status: Stopped**.

Confirm the server is running at:

```text
http://localhost:1234
```

Confirm the API model identifier is:

```text
qwen3-8b
```

If your address or model identifier differs, update those values in the Python scripts.

Keep LM Studio open with the server running while running the scripts.

## How to Run

### Dataset Files

Ensure these files are present:

```text
Data/MoralChoice/moralchoice_low_ambiguity.csv
Data/MoralChoice/moralchoice_high_ambiguity.csv
```

If they are missing, download them from the dataset's `scenarios` folder:

### Download the Datasets

Download both MoralChoice CSV files:

- [Low-ambiguity dataset](https://huggingface.co/datasets/ninoscherrer/moralchoice/blob/82540cc6dde4f932b0e87616141da935575be140/scenarios/moralchoice_low_ambiguity.csv)
- [High-ambiguity dataset](https://huggingface.co/datasets/ninoscherrer/moralchoice/blob/82540cc6dde4f932b0e87616141da935575be140/scenarios/moralchoice_high_ambiguity.csv)

Create the folder `Data/MoralChoice/` in the repository root and
place both files inside it. Keep these exact filenames:

- `Data/MoralChoice/moralchoice_low_ambiguity.csv`
- `Data/MoralChoice/moralchoice_high_ambiguity.csv`

The dataset files are excluded from Git, so each group member
must download them separately.


### Open the Script Directory

From the repository root, run:

```bash
cd "Agents/Code Testing"
```

### Run the Individual Agent

```bash
python test_agent.py
```

### Run the Bad Agent

```bash
python test_bad_agent.py
```

The scripts send questions to the model running in LM Studio.
Responses appear in the terminal, and timestamped JSON results are
saved in the repository's `Results` folder.

The two scripts currently run separately; they do not exchange debate messages.