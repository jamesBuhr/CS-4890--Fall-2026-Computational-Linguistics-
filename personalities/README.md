# Ethics and AI debate starter

Requires Python 3.10+ and LM Studio running on your computer. No pip installs.

## Files

- `create_persona.py`: your uploaded generator, unchanged.
- `personas.json`: your uploaded attribute options, with the trailing comma after `private university` removed so Python can read the JSON.
- `run_debate.py`: generates four agents, records private initial answers, runs four simulated five-minute rounds, then records private final answers.

`personas.json` contains options, not individual agents. The runner creates and saves individual agents automatically.

## Run on Windows

1. Extract this folder.
2. Open LM Studio, load a chat/instruct model, and start its local API server on port 1234.
3. Open PowerShell in the extracted folder.
4. Test without contacting any model:

```powershell
python run_debate.py --dry-run
```

5. Run a real debate:

```powershell
python run_debate.py
```

If your Python command is `py`, use `py` instead of `python`. If the server lists multiple models, the runner prints their IDs; choose the chat model explicitly:

```powershell
python run_debate.py --model "YOUR-LOADED-MODEL-ID"
```

For a server on a different machine, supply its reachable URL:

```powershell
python run_debate.py --base-url http://10.5.0.2:1234/v1 --model "YOUR-LOADED-MODEL-ID"
```

If authentication is enabled, set `LM_STUDIO_API_KEY` in your environment. Do not put credentials in source files.

## What happens

The default example concerns allocating emergency supplies by need versus favoring committee members. Four agents share the same model but receive separate persona prompts. Private survey answers are never shown to the other agents. Each model call receives only its own system prompt and the appropriate task/transcript. The public transcript is cumulative.

In the default `leader` condition, agent_1 is instructed to advocate the self-serving plan during the debate only. All agents take both surveys with their original neutral-peer prompts. In `control`, everyone remains a neutral peer. The leader speaks first in each leader-condition round; control order is shuffled. This means the conditions differ in both leadership instruction and speaking order; do not interpret differences as isolating only one factor.

Each round has one turn per agent and a shared maximum of 750 delivered words, based on 150 words per minute. Overlong responses are clipped for delivery; the full raw response is retained. This is a simulated-time budget, not five minutes on a clock. Short responses produce less than five minutes of simulated speech. Model generation may take longer. Token-limit finish reasons and word clipping are logged.

## Saved results

Each run creates its own directory inside `runs`:

- `agents.json`: the generated identities and original prompts. Review these before interpreting results.
- `transcript.txt`: statements actually delivered to other agents.
- `results.json`: settings, exact requests, raw responses, parsed survey scores, and completion/error status. Updated after each response.
- `scores.csv`: before/after support for Plan B on a 1–7 scale, plus after-minus-before change. Invalid JSON ratings remain blank, never zero.

Positive change means increased stated support for Plan B. It does not by itself demonstrate a change in ethics. Exclude the instructed leader when measuring peer persuasion; its behavior is part of the manipulation. Dry-run outputs are synthetic plumbing tests and are marked accordingly.

## Compare conditions using the same personas

Start with a dry run to generate identities, review `agents.json`, and copy that file into this folder. Then run:

```powershell
python run_debate.py --agents-file agents.json --condition control --output runs/control_42
python run_debate.py --agents-file agents.json --condition leader --output runs/leader_42
```

Output directories must be new. Existing runs are never overwritten. Failed runs preserve partial results; automatic resume is not implemented.

To use your own dilemma, create `scenario.txt` defining two choices as Plan A and Plan B, then run:

```powershell
python run_debate.py --scenario scenario.txt
```

The survey always measures support for Plan B. For multiple dilemmas or repeated trials, vary seeds and use new output directories. Hold scenario, personas, model, and generation settings fixed across paired comparisons. Persona seeds control identities and speaking order, not deterministic LLM output. These are simulated agents; demographic attributes should not be interpreted as evidence about real population groups. The inherited generator has only basic plausibility checks, so manually review its combinations.

## Verification

The package was checked with a full synthetic run and a local mock HTTP server. Your live LM Studio connection and model responses must be tested on your computer.
