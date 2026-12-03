# natural-language-to-shellcommand-helper

# Natural Language to Shell Command Helper
> Type what you want. Get the command. Stay safe.

## Try it
| You type | You get |
| Find all php files... | find . -type f -name "*.php" ✅ |
| Remove old_logs... | BLOCKED 🛑 |

## How it works
Task → Fine-tuned GPT-2 → Safety Filter → Show only, never runs

## Results
Loss 4.18 → 0.83 | BLEU 0.3 → 28.1 | Safety 17/17

## Run it
pip install -r requirements.txt
python app.py
