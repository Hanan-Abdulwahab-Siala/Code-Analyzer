# Code Analyzer

A GPU-powered application for analyzing Mamba/Python/Java code using a fine-tuned Mistral LLM or a fine-tuned DeepSeek LLM.

The project provides:

- A Gradio web interface
- A command-line analyzer
- LoRA adapter and full-model options
- Optional KCL CREATE HPC scripts for the project author's GPU workflow

---

## Project Structure

A typical project structure is:

```text
Code-Analyzer/
│
├── README.md
├── requirements.txt
│
├── analyze.py
├── app.py
├── model_service.py
│
├── input/
│   └── sample.txt
│   └── sample.py
│   └── sample.java
│
├── output/
│   └── output.txt
│
└── KCL/
    └── run_kcl_analyze.sh
    └── run_kcl_gradio.sh

```

---

## Requirements

Recommended:

- Python 3.10+
- PyTorch
- Transformers
- PEFT
- Accelerate
- SentencePiece
- Safetensors
- Protobuf
- Huggingface_hub
- Gradio
- NVIDIA GPU with CUDA support for GPU inference

---
## Installation

### 1. Clone the Repository

Clone the Code-Analyzer repository:

```bash
git clone https://github.com/Hanan-Abdulwahab-Siala/Code-Analyzer.git
cd Code-Analyzer
```

### 2. Create a Virtual Environment

Create a Python virtual environment:

**Linux / macOS / HPC**

```bash
python3 -m venv ~/venvs
```

**Windows**

```bash
python -m venv .venv
```

### 3. Activate the Virtual Environment

**Linux / macOS / HPC**

```bash
source ~/venvs/bin/activate
```

**Windows CMD**

```cmd
.venv\Scripts\activate.bat
```

**Windows PowerShell**

```powershell
.\.venv\Scripts\Activate.ps1
```

### 4. Upgrade pip

Upgrade pip to the latest version:

```bash
python -m pip install --upgrade pip
```

### 5. Install the Dependencies

Install the required Python packages:

```bash
python -m pip install -r requirements.txt
```

**Note for KCL HPC users:** Ensure that the appropriate Python environment is loaded and activated before installing dependencies. If you encounter an Expat library conflict, check the `LD_LIBRARY_PATH` configuration and ensure that incompatible Anaconda libraries are not interfering with the system Python installation.

After installation, verify that Gradio is available:

```bash
python -c "import gradio; print(gradio.__version__)"
```

---
## Running

### 1. [Running via Gradio Web Interface](./documentation/README1.md)
### 2. [Running from the Command-Line](./documentation/README2.md)
### 3. [Running Using KCL CREATE HPC Workflow with Gradio](./documentation/README3.md)
### 4. [Running Using KCL CREATE HPC Workflow without Gradio](./documentation/README4.md)

If you are not using the KCL CREATE environment, you can ignore the HPC scripts (3 and 4) and run the project using the normal Python environment.

---

## Expected Model Response

The model is instructed to return a Python dictionary containing exactly two top-level keys:

```python
{
    "Flaws": ...,
    "Refactored Versions": ...
}
```

For example:

```python
{
    "Flaws": [
        {
            "Flaw": "Example flaw",
            "Explanation": "Explanation of the detected problem."
        }
    ],
    "Refactored Versions": [
        "def corrected_function():\n    pass"
    ]
}
```

## Formatting Output

We use a function that converts the parsed dictionary into readable output.

Example:

```text
Flaws:
- Example flaw: Explanation of the problem.

Refactored versions code:
def corrected_function():
    ...
```

---

## Related GitHub repositories

- **Mamba:** [Mamba](https://github.com/Hanan-Abdulwahab-Siala/Mamba)
- **Python:** [PyFlows](https://github.com/Hanan-Abdulwahab-Siala/PyFlows)
- **Java:** [JavaFlaws](https://github.com/Hanan-Abdulwahab-Siala/JavaFlaws)
  
---

## Supported Models

The project uses models hosted on Hugging Face. You may need to make sure the required model repositories are accessible from your environment.

Model identifiers used by the project include:

### Base Model

- 👉 [mistralai/Mistral-7B-v0.3](https://huggingface.co/mistralai/Mistral-7B-v0.3)
- 👉 [deepseek-ai/deepseek-coder-6.7b-base](https://huggingface.co/deepseek-ai/deepseek-coder-6.7b-base)

### LoRA Adapter Models
#### Mistral
`Mamba`  
- 👉 [Version 1: HA-Siala/Mamba-v0.1](https://huggingface.co/HA-Siala/Mamba-v0.1)  
- 👉 [Version 2: HA-Siala/Mamba-v0.2](https://huggingface.co/HA-Siala/Mamba-v0.2)  
  
`Python`
- 👉 [Version 1: HA-Siala/Detect-Flaws-v0.1](https://huggingface.co/HA-Siala/Detect-Flaws-v0.1)  
- 👉 [Version 2: HA-Siala/Detect-Flaws-v0.2](https://huggingface.co/HA-Siala/Detect-Flaws-v0.2)  
- 👉 [Version 1: HA-Siala/RefactoringPy-v0.1](https://huggingface.co/HA-Siala/RefactoringPy-v0.1)  

`Java`
- 👉 [Version 1: HA-Siala/RefactoringJava-v0.1](https://huggingface.co/HA-Siala/RefactoringJava-v0.1)  

#### DeepSeek
`Mamba`  
- 👉 [Version 1: HA-Siala/Mamba-DeepSeek-v0.1](https://huggingface.co/HA-Siala/Mamba-DeepSeek-v0.1)  

`Python`
- 👉 [Version 1: HA-Siala/RefactoringPy-DeepSeek-v0.1](https://huggingface.co/HA-Siala/RefactoringPy-DeepSeek-v0.1)  

`Java`
- 👉 [Version 1: HA-Siala/RefactoringJava-DeepSeek-v0.1](https://huggingface.co/HA-Siala/RefactoringJava-DeepSeek-v0.1)  

### Full Models
#### Mistral
`Mamba`  
- 👉 [Version 1: HA-Siala/Mamba-full-v0.1](https://huggingface.co/HA-Siala/Mamba-full-v0.1)  
- 👉 [Version 2: HA-Siala/Mamba-full-v0.2](https://huggingface.co/HA-Siala/Mamba-full-v0.2)  

`Python`
- 👉 [Version 1: HA-Siala/Detect-Flaws-full-v0.1](https://huggingface.co/HA-Siala/Detect-Flaws-full-v0.1)
- 👉 [Version 2: HA-Siala/Detect-Flaws-full-v0.2](https://huggingface.co/HA-Siala/Detect-Flaws-full-v0.2)
- 👉 [Version 1: HA-Siala/RefactoringPy-full-v0.1](https://huggingface.co/HA-Siala/RefactoringPy-full-v0.1)

`Java`
- 👉 [Version 1: HA-Siala/RefactoringJava-full-v0.1](https://huggingface.co/HA-Siala/RefactoringJava-full-v0.1)

#### DeepSeek
`Mamba`
- 👉 [Version 1: HA-Siala/Mamba-DeepSeek-full-v0.1](https://huggingface.co/HA-Siala/Mamba-DeepSeek-full-v0.1)

`Python`
- 👉 [Version 1: HA-Siala/RefactoringPy-DeepSeek-full-v0.1](https://huggingface.co/HA-Siala/RefactoringPy-DeepSeek-full-v0.1)

`Java`
- 👉 [Version 1: HA-Siala/RefactoringJava-DeepSeek-full-v0.1](https://huggingface.co/HA-Siala/RefactoringJava-DeepSeek-full-v0.1)

The full-model workflow loads the complete checkpoint directly.

Please review the applicable model licenses and terms before redistributing model files or using them commercially.

---

## Contact

<div align="center">

<table>
  <tr>
    <td align="left"><strong>Student:</strong> Hanan Abdulwahab Siala</td>
    <td align="left"><strong>Supervisor:</strong> Kevin Lano</td>
  </tr>
  <tr>
    <td align="left"><a href="mailto:hanan.siala@kcl.ac.uk">hanan.siala@kcl.ac.uk</a></td>
    <td align="left"><a href="mailto:kevin.lano@kcl.ac.uk">kevin.lano@kcl.ac.uk</a></td>
  </tr>
</table>

King's College London<br>
2026

</div>

---
