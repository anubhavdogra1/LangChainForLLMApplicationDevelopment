# LangChain for LLM Application Development

This repository contains my notes, code, and completed notebooks from the **[LangChain for LLM Application Development](https://www.deeplearning.ai/short-courses/langchain-for-llm-application-development/)** short course by [DeepLearning.AI](https://www.deeplearning.ai/), in partnership with LangChain.

## 🏆 Certification

I completed this course and earned a certificate of accomplishment:

**[View my certificate](https://www.deeplearning.ai/accomplishments/8744c0f7-9aab-47ca-901f-cc8406bdd815?accomplishmentId=8744c0f7-9aab-47ca-901f-cc8406bdd815&usp=sharing)**

## 📚 Contents

| Notebook | Topics Covered |
|---|---|
| [`ModelPromptParser.ipynb`](./ModelPromptParser.ipynb) | Direct OpenAI API calls, LangChain prompt templates, models, and output parsers |
| [`Memory.ipynb`](./Memory.ipynb) | `ConversationBufferMemory`, `ConversationBufferWindowMemory`, `ConversationTokenBufferMemory`, `ConversationSummaryMemory` |
| [`Chains.ipynb`](./Chains.ipynb) | `LLMChain`, `SimpleSequentialChain`, `SequentialChain`, Router Chains |
| [`QnA.ipynb`](./QnA.ipynb) | Question answering over documents using embeddings and vector stores |
| [`Evaluation.ipynb`](./Evaluation.ipynb) | Example generation, manual evaluation/debugging, LLM-assisted evaluation |
| [`Agents.ipynb`](./Agents.ipynb) | Built-in tools (DuckDuckGo, Wikipedia), defining custom tools |

### Data Files

- `Data.csv` — Sample product review data used in the Models/Prompts/Output Parsers and Evaluation notebooks
- `OutdoorClothingCatalog_1000.csv` — Outdoor clothing product catalog used for the Q&A-over-documents examples

## 🛠️ Setup

### Prerequisites

- Python 3.9+
- An [OpenAI API key](https://platform.openai.com/account/api-keys)

### Installation

1. Clone this repository:
   ```bash
   git clone <your-repo-url>
   cd <your-repo-name>
   ```

2. (Recommended) Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Create a `.env` file in the project root with your API key:
   ```
   OPENAI_API_KEY=your-api-key-here
   ```

5. Launch Jupyter:
   ```bash
   jupyter notebook
   ```

### Dependencies

This project pins specific package versions to match the environment the course was originally built on:

```
openai==0.27.7
langchain==0.0.179
python-dotenv==1.0.0
jupyter_server==2.7.2
wikipedia==1.4.0
pandas==2.0.1
urllib3==1.26.16
docarray==0.37.0
tiktoken==0.4.0
```

> **Note:** If you're on macOS and have `urllib3` 2.x installed, you may run into an OpenSSL compatibility error. Pinning `urllib3==1.26.16` resolves this.

> **Note:** `VectorstoreIndexCreator` in `QnA.ipynb` originally relied on `text-davinci-003`, which was deprecated on January 1, 2024. The notebook has been updated to use `gpt-3.5-turbo-instruct` instead.

## Acknowledgments

- Course created by [DeepLearning.AI](https://www.deeplearning.ai/) and [LangChain](https://www.langchain.com/)
- Instructors: Harrison Chase and Andrew Ng

## ✍️ Contact 

**Anubhav Dogra**

anubhavdogra7@gmail.com

---

## 📄 License

This project is licensed under the **MIT License** — see the LICENSE file for details.
