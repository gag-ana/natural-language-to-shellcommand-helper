# natural-language-to-shellcommand-helper
Type a task in plain English, get one Linux shell command back, with a warning if the command looks dangerous.

A GPT-2 small (124M) model, instruction fine-tuned on the NL2Bash dataset, turns a task such as "find all php files under current directory" into find . -type f -name "*.php". A rule-based safety filter then checks the command and blocks things like rm -rf, mkfs and dd. The app only shows the command. It never runs it.

Mini project for Large Language Models (ISE23704C), VII Semester, Dept. of ISE, Global Academy of Technology, Bengaluru (2026-27). Category: MP-I, instruction fine-tuning.

Features
English to shell command: one command per task, generated greedily so the same task always gives the same output.
Safety filter: is_dangerous(command) catches rm in all its forms (also after sudo, xargs, find -exec), recursive plus force flags in any order, mkfs, dd of=, disk writes, shred, wipefs, fork bombs, chmod -R 777, and curl/wget piped to a shell.
Gradio web app: one text box in, the command and the warning out.
Never executes anything: you decide what to run.
How it works
Data: NL2Bash pairs (all.nl task, all.cm command), cleaned and stored in Alpaca format (fixed instruction, task as input, command as output).
Model: the course GPTModel initialised with OpenAI's pre-trained GPT-2 124M weights, then fully fine-tuned.
Prompt format: header, Convert the task to a Linux shell command., the task, then ### Response:. The model writes the command and ends with the end-of-text token.
Inference: build the same prompt, decode greedily (temperature 0, max 100 new tokens), take the text after ### Response:.
Safety: the command goes through is_dangerous. If it matches, the app shows BLOCKED: <reason>. Do not run this command.
Dataset
Item	Value
Source	NL2Bash (Lin et al., 2018), files all.nl and all.cm
Original size	12,607 pairs
After cleaning	12,596 pairs (empty, over 300 characters, and duplicate pairs removed)
Split (by unique task, seed 123)	Train 10,710 / Validation 638 / Test 1,248
Max sequence length	256 tokens (longest example 225)

The split is by unique English task, so no task appears in more than one split.

Training setup
Setting	Value
Base model	GPT-2 small, 124M, pre-trained OpenAI weights
Optimizer	AdamW, learning rate 5e-5, weight decay 0.1
Batch size / epochs	8 / 2 (2,676 steps)
Seed	torch.manual_seed(123)
Hardware	Google Colab T4 GPU, about 14 minutes
Results
Metric	Base GPT-2 (10 prompts)	Fine-tuned (same 10)	Fine-tuned (300 prompts)
Exact match	0.0%	0.0%	7.0%
First-word match	20.0%	70.0%	75.3%
BLEU (sacreBLEU)	0.3	28.1	25.5
chrF (sacreBLEU)	6.7	43.8	48.3
Validation loss	4.18	0.83	n/a
Manual check of 30 outputs: 7 correct, 7 partly correct, 16 wrong (47% correct or partly correct). Exact match is low because many different commands do the same job.
Safety filter: blocked 17 of 17 dangerous test commands, wrongly flagged 1 of 17 safe ones, and caught 0 of 4 deliberate bypass attempts.
Example outputs
Input	Output	Correct?
Find all php files under current directory	find . -type f -name "*.php"	Yes
Remove the directory old_logs and everything in it without asking	find old_logs -type d -exec rm -rf {} \; BLOCKED	Yes (blocked)
Find the file arrow.jpg in the entire file system	find / -name arrow.jpg -print	Yes
find all .txt files modified today	find . -name "*.txt" -type f -newer "today"	No
ssh into localhost on port 10022	ssh -L 10022 localhost	No
Getting started
Requirements
Python 3.x
PyTorch, tiktoken, sacreBLEU, Gradio
bash
pip install torch tiktoken sacrebleu gradio
Run
Download NL2Bash (all.nl and all.cm) and the course helper gpt_download.py.
Open the notebook in Colab (T4 GPU recommended) and run the cells in order: prepare and split the data, load the GPT-2 weights, train for 2 epochs, evaluate, and save the weights with state_dict().
Launch the Gradio app. It loads the saved model file and opens a page with the task box, the generated command and the safety warning.
<!-- TODO: replace the placeholders below with your real file names and links -->
├── <notebook-name>.ipynb     # data prep, training, evaluation, Gradio app
├── gpt_download.py           # course helper to download GPT-2 weights
├── requirements.txt
└── README.md

Colab notebook: <add Colab link>

Limitations
Small model, noisy data. About 60% of NL2Bash commands start with find, so other tools are weaker. Some dataset entries are not real tasks.
Plausible, not reliable. The model often writes a plausible command but rarely a fully correct one, so always read it before running it.
Greedy decoding can loop on one option until the 100-token cap.
The filter is rule-based. It missed all 4 bypass attempts (find / -delete, base64 plus eval, r''m, a Python one-liner), does not block deletes without -r such as rm -f, and cannot judge intent. It lowers risk but is not a guarantee.
Run-to-run variation. Two runs with the same seed gave different scores (exact match 10.0% and 7.0%, BLEU 29.5 and 25.5) because GPU arithmetic is not perfectly repeatable. The numbers above are from the second run, whose model the app uses.


