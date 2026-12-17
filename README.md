# Listening-Machine
A machine that listens to what is being said.

In order to launch it from the command line or as a Python subprocess:
```bash
echo "Theodotos-Alexandreus: Are you listening, machine?" \
  | uvx listening-machine \
    --provider-api-key sk-proj-... \
    --github-token ghp_... 
```

Or, with a local pip installation:
```bash
pip install listening-machine
```
Set the environment variables:
```bash
export PROVIDER_API_KEY="sk-proj-..."
export GITHUB_TOKEN="ghp_..."
```
Then:
```bash
listening-machine -a multilogue.txt
```
Or:
```bash
listening-machine multilogue.txt > response.txt
```
Or:
```bash
listening-machine -a multilogue.txt > tmp && echo tmp > multilogue.txt
```

Or use it in your Python code:
```Python
# Python
import listening_machine
```
