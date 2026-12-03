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



