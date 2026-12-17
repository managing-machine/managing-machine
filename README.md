# Managing-Machine
A machine that manages execution of tasks.

In order to launch it from the command line or as a Python subprocess:
```bash
echo "Theodotos-Alexandreus: Stop that task, machine!" \
  | uvx managing-machine \
    --provider-api-key sk-proj-... \
    --github-token ghp_... 
```

Or, with a local pip installation:
```bash
pip install managing-machine
```
Set the environment variables:
```bash
export PROVIDER_API_KEY="sk-proj-..."
export GITHUB_TOKEN="ghp_..."
```
Then:
```bash
managing-machine -a multilogue.txt
```
Or:
```bash
managing-machine multilogue.txt > response.txt
```
Or:
```bash
managing-machine -a multilogue.txt > tmp && echo tmp > multilogue.txt
```

Or use it in your Python code:
```Python
# Python
import managing_machine
```
