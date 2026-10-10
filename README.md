# CS-4890--Fall-2026-Computational-Linguistics-

# Measuring How an Agent's Ethical Decisions Change Based on Group Behavior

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