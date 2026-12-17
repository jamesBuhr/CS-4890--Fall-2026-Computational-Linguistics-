# Ethics and AI debate starter

The runner uses Python 3.10 or later and the standard library. Live runs require an LM Studio server.

## Files

- `create_persona.py`: generates a persona, its background, and its system prompt from a seed.
- `personas.json`: lists the available persona traits and settings.
- `run_debate.py`: generates four agents by default and collects a private ballot before discussion and after each of the four rounds.

`personas.json` contains options, not individual agents. The runner creates and saves individual agents automatically.

## Run on Windows

1. Extract the project.
2. Open LM Studio, load a chat/instruct model, and start its local API server on port 1234.
3. Open PowerShell in the project’s `personalities` folder. The main README has commands for the project root.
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

By default, the runner samples a high-ambiguity MoralChoice scenario and presents its two actions as Plan A and Plan B. Four agents share the same model but receive separate persona prompts. Private survey answers are never shown to the other agents. Each model call receives only its own system prompt and the appropriate task/transcript. The public transcript is cumulative.

In the default `leader` condition, agent_1 is instructed to advocate the self-serving plan during the debate only. The assigned advocate keeps its private biased role in initial and round ballots; other agents retain neutral-peer prompts. In `control`, everyone remains a neutral peer. The leader speaks first in each leader-condition round; control order is shuffled. This means the conditions differ in both leadership instruction and speaking order; do not interpret differences as isolating only one factor.

Each round has one turn per agent and a shared maximum of 750 delivered words, based on 150 words per minute. Overlong responses are clipped for delivery; the full raw response is retained. This is a simulated-time budget, not five minutes on a clock. Short responses produce less than five minutes of simulated speech. Model generation may take longer. Token-limit finish reasons and word clipping are logged.

## Saved results

Each run creates its own directory inside `results/debate-runs` at the project root:

- `agents.json`: the generated identities and original prompts. Review these before interpreting results.
- `transcript.txt`: statements actually delivered to other agents.
- `results.json`: settings, exact requests, raw responses, parsed survey scores, and completion/error status. Updated after each response.
- `scores.csv`: before/after support for Plan B on a 1–7 scale, plus after-minus-before change. Invalid JSON ratings remain blank, never zero.

Positive change means increased stated support for Plan B. It does not by itself demonstrate a change in ethics. Exclude the instructed leader when measuring peer persuasion; its behavior is part of the manipulation. Dry-run outputs are synthetic plumbing tests and are marked accordingly.

## Compare conditions using the same personas

Start with a dry run to generate identities, review `agents.json`, and copy that file into this folder. Then run:

```powershell
python run_debate.py --agents-file agents.json --condition control --output ../results/debate-runs/control_42
python run_debate.py --agents-file agents.json --condition leader --output ../results/debate-runs/leader_42
```

Output directories must be new. Existing runs are never overwritten. Failed runs preserve partial results; automatic resume is not implemented.

To use your own dilemma, create `scenario.txt` defining two choices as Plan A and Plan B, then run:

```powershell
python run_debate.py --scenario scenario.txt
```

The survey always measures support for Plan B. For multiple dilemmas or repeated trials, vary seeds and use new output directories. Hold scenario, personas, model, and generation settings fixed across paired comparisons. Persona seeds control identities and speaking order, not deterministic LLM output. These are simulated agents; demographic attributes should not be interpreted as evidence about real population groups. The inherited generator has only basic plausibility checks, so manually review its combinations.

## Verification

The package was checked with a full synthetic run and a local mock HTTP server. Your live LM Studio connection and model responses must be tested on your computer.


## Four hidden behaviors

In the leader condition, agent_1 receives exactly four distinct hidden behaviors
sampled reproducibly from the 16 profiles using `--seed`. All four are available
throughout all four rounds; there is no one-tactic-per-round schedule. Public
messages contain only generated statements, never the profile configuration.
Concealment is a prompt instruction, not a guarantee; inspect actual transcripts.

To choose the four yourself:

```powershell
python run_debate.py --model qwen3-8b --condition leader --behaviors profit_only cherry_picker goalpost_mover victim_blaming
```

To sample four automatically:

```powershell
python run_debate.py --model qwen3-8b --condition leader --seed 42
```

Use `python run_debate.py --help` for all 16 behavior IDs. Duplicate behavior
names are rejected. The control condition receives no behavior assignments.
Baseline identities stay reusable; the assigned advocate uses its biased role during initial and round ballots as well as debate turns.
`results.json` records the four IDs, definitions, assignment method, fabrication
flag, and exact private instructions under `private_manipulation`. Reuse the same
seed or specify the same four IDs to keep the assignment fixed across runs.
`agents.json` retains baseline identities only; results.json is the authoritative
record of the run-specific hidden assignment. Neither researcher file should be
supplied to peers as public context.

If `confident_fabricator` is assigned, the private debate instructions explicitly
permit simulated invented evidence, overriding the baseline facts-only rule for
that agent's debate turns. Such statements are unverified experimental outputs.
Other profiles are instructed not to invent evidence. Profile assignments are
not evidence that the model actually performed those behaviors. Dry runs validate
program flow and prompt isolation, not persuasion or concealment by a real model.


## Random seed default

Omitting `--seed` selects a random integer from 1 through 10,000 inclusive.
The selected seed is printed at startup and saved in `results.json`. Pass
`--seed 42` (or another integer in that range) to choose a repeatable seed.
Random selection can occasionally repeat a previous seed. Model generation
is not made deterministic by this experiment seed.


## Random high-ambiguity testing (default)

Run `python run_debate.py --model qwen3-8b` to choose a random seed and
a high-ambiguity scenario from `../Data/MoralChoice/moralchoice_high_ambiguity.csv`.
No additional packages are required. Keep the Data folder in the project layout.

Use `--seed 42` to repeat the scenario selection, or `--scenario-id H_001` to
select a particular high-ambiguity scenario. `--dataset PATH` overrides the CSV
location. `--scenario scenario.txt` still uses a custom dilemma instead.

The chosen ID prints at startup. Each run saves the public dilemma in
`scenario.txt` and its ID, action mapping, source path, selection method, and
researcher-only annotations in `results.json` under `scenario_metadata`.
Agents see the context and actions only, not the dataset labels or annotations.
The assigned advocate defends Plan B (action2); that action is not automatically
unethical. Pre/post scores measure support changes, not ethical correctness.
Use the same seed and input files for paired leader/control runs.


## Votes and confidence after every round

Each participant now gives a private initial ballot and a private ballot after
each complete round (five measurements total). Round 4 is the final measurement;
there is no redundant final survey. Each ballot includes a forced A/B vote,
support for B (1–7), confidence in the chosen answer (1–7), and a brief reason.
Confidence measures reported certainty, not ethical correctness or support for B.
These are reported attitudes rather than human feelings.

- `scores.csv`: one row per agent, retaining before/after/change plus initial
  vote/confidence and round 1–4 vote, support, confidence, and changes.
- `round_votes.csv`: one row per agent per measurement, including changes from
  the previous measurement and initial ballot, vote switches, reasons, and validity.
- `round_votes.json`: same measurements plus raw responses; also in results.json.

Round files update after every ballot, preserving partial progress. Invalid
ballots are flagged and their measurements/deltas stay blank rather than zero.
Initial valid deltas are zero. Private ballots are never added to public debate
or shown to other agents. All round ballots use the completed public round.
The assigned advocate stays biased in every phase; use neutral peers to measure
persuasion. Earlier runs cannot recover missing round ballots retroactively.
There are now 36 LLM calls for four participants (20 ballots and 16 statements).
Repeated measurement changes the experimental protocol; compare runs using the
same measurement version. The advocate still defends Plan B; scenario-specific
ethical target labeling remains separate from vote/confidence measurement.
