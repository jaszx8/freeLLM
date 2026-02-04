\# FreeLLM – Windows LiteLLM Setup Guide



This guide explains how to run \*\*LiteLLM Proxy on Windows\*\* using Python and a virtual environment. It is intended for \*\*educational and experimental use only\*\*.



---



\## Requirements



\* Windows 10 / 11

\* Python \*\*3.11 (recommended)\*\*

\* Git

\* Terminal (Command Prompt / PowerShell)



> ⚠️ Python 3.13 / 3.14 may cause CLI issues with some packages. Use \*\*Python 3.11\*\* for best compatibility.



---



\## Step 1: Verify Python Installation



Check installed Python versions:



```bat

py -0

```



If Python 3.11 is not installed:



```bat

winget install Python.Python.3.11

```



Verify:



```bat

py -3.11 --version

```



---



\## Step 2: Clone the FreeLLM Repository



```bat

git clone https://github.com/<your-org-or-repo>/freeLLM.git

cd freeLLM

```



---



\## Step 3: Create and Activate Virtual Environment



```bat

py -3.11 -m venv .venv

.venv\\Scripts\\activate

```



You should see:



```text

(.venv)

```



---



\## Step 4: Upgrade pip (inside venv)



```bat

python -m pip install --upgrade pip

```



---



\## Step 5: Install LiteLLM



```bat

pip install litellm

```



Verify installation:



```bat

litellm --version

```



Expected output:



```text

LiteLLM: Current Version = x.xx.x

```



---



\## Step 6: Create `config.yaml`



Create a file named \*\*config.yaml\*\* in the project root:



```yaml

model\_list:

&nbsp; - model\_name: llama3

&nbsp;   litellm\_params:

&nbsp;     model: ollama/llama3

&nbsp;     api\_base: http://localhost:11434

```



> ℹ️ This example assumes you are using \*\*Ollama\*\* locally.



---



\## Step 7: Start LiteLLM Proxy



```bat

litellm --config config.yaml

```



If successful, you will see:



```text

Uvicorn running on http://0.0.0.0:4000

```



---



\## Step 8: Test the Proxy



Open a \*\*new terminal\*\* and run:



```bat

curl http://localhost:4000/v1/chat/completions ^

&nbsp; -H "Content-Type: application/json" ^

&nbsp; -d "{\\"model\\":\\"llama3\\",\\"messages\\":\[{\\"role\\":\\"user\\",\\"content\\":\\"Hello from Windows!\\"}]}"

```



If you receive a JSON response → ✅ Proxy is working.



---



\## Common Errors \& Fixes



\### ❌ `'litellm' is not recognized`



✔ Ensure virtual environment is activated.



```bat

.venv\\Scripts\\activate

```



---



\### ❌ `No module named litellm.\_\_main\_\_`



✔ LiteLLM CLI is exposed as `litellm`, not `python -m litellm`.



---



\### ❌ `Config file not found: config.yaml`



✔ Ensure `config.yaml` exists in the current directory.



---



\## Disclaimer



\* No SLA or uptime guarantee

\* No privacy guarantees

\* No production reliability

\* \*\*Do not send sensitive or private data\*\*



This setup is strictly for \*\*learning and experimentation\*\*.



---



\## Next Steps



\* Add more models (Mistral, DeepSeek)

\* Share your endpoint with FreeLLM

\* Add Redis, auth, or logging

\* Build a MERN or Python app on top of this proxy



---



Happy hacking 🚀



