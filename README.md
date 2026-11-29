<p align="center">
  <img src=".github/readme/banner.svg" alt="LinkedIn Post Automation" width="100%"/>
</p>

<h1 align="center">LinkedIn Post Automation</h1>

<p align="center"><b>Research, write, illustrate and schedule LinkedIn posts automatically</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit"/>
  <img src="https://img.shields.io/badge/Groq_LLM-F55036?style=for-the-badge" alt="Groq LLM"/>
  <img src="https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini"/>
  <img src="https://img.shields.io/badge/LinkedIn_API-0A66C2?style=for-the-badge" alt="LinkedIn API"/>
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite"/>
</p>

<p align="center">
  <a href="#-tech-stack">Tech Stack</a> •
  <a href="#-problem-statement">Problem</a> •
  <a href="#-solution">Solution</a> •
  <a href="#-workflow">Workflow</a> •
  <a href="#-code-snippet">Code</a> •
  <a href="#-getting-started">Getting Started</a>
</p>

---

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| **UI** | Streamlit |
| **LLM** | Groq / Gemini |
| **Research** | Serper + RSS feeds |
| **Images** | Pexels / generated |
| **Publishing** | LinkedIn API + scheduler |
| **History** | SQLite |

## ❗ Problem Statement

> Posting on LinkedIn regularly takes hours of research, writing and finding images. Most people give up on consistency.

## 💡 Solution

The app fetches fresh news on a topic, summarises it with an LLM, formats a post, attaches an image and publishes or schedules it to LinkedIn, keeping a history in SQLite.

## 🔄 Workflow

<p align="center">
  <img src=".github/readme/workflow.svg" alt="Workflow diagram" width="100%"/>
</p>

<details>
<summary><b>Step by step</b></summary>

1. Pick a topic
2. Fetch news and sources
3. Summarise with LLM
4. Format post
5. Generate or fetch image
6. Schedule and publish
7. Log to SQLite

</details>

## 🧩 Code Snippet

From [`core/automation.py`](core/automation.py):

```python
    def run(self, day_index: int = None):
        if day_index is None:
            day_index = datetime.datetime.now().weekday()
        
        try:
            # 1-5. Preparation
            data = self.prepare_post(day_index)
            if not data:
                return False

            if self.dry_run:
                print("\n🧪 [DRY RUN] Post Content:")
                print("-" * 30)
                print(data['final_post'])
                print("-" * 30)
                print(f"🧪 [DRY RUN] Image would be: {data['image_path']}")
                return True

            # 6. Publishing
            return self.publish_post(data)

        except Exception as e:
```

## 🚀 Getting Started

```bash
git clone https://github.com/chyk2468/Linkedin-Post-Automation.git
cd Linkedin-Post-Automation
pip install -r requirements.txt
streamlit run app.py
```

> **Note:** Copy `config/.env.example` to `.env` and add Groq/Gemini, Serper, Pexels and LinkedIn tokens.

## 📁 Project Structure

```text
Linkedin-Post-Automation/
├── .streamlit/
├── assets/  (5 files)
├── config/  (3 files)
├── core/  (9 files)
├── data/  (2 files)
├── docs/  (2 files)
├── src/
├── app.py
├── architecture.html
├── README.md
├── requirements.txt
└── run_poster.bat
```

---

<p align="center">Built by <a href="https://github.com/chyk2468"><b>@chyk2468</b></a> · ⭐ Star this repo if it helped you</p>
