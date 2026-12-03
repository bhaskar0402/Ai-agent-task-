<div align="center">

# 🌍 Tourist Intelligence Toolkit
### Multi-agent travel research, insight synthesis & AI image generation

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/CrewAI-111827?style=for-the-badge" alt="CrewAI" />
  <img src="https://img.shields.io/badge/OpenAI-GPT--4o-412991?style=for-the-badge&logo=openai&logoColor=white" alt="OpenAI GPT-4o" />
  <img src="https://img.shields.io/badge/Google-Gemini-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Google Gemini" />
  <img src="https://img.shields.io/badge/DALL·E--3-Image%20Generation-10A37F?style=for-the-badge&logo=openai&logoColor=white" alt="DALL-E 3" />
</p>

**Turn a country and city into a structured collection of tourist attraction research, synthesized descriptions, and generated image links.**

[Explore the workflow](#-how-it-works) · [Get started](#-getting-started) · [Inspect the agents](#-the-agent-team)

</div>

---

## ✨ Project at a Glance

| 🧭 Discover | 📝 Research | 🧠 Synthesize | 🎨 Generate |
|:---:|:---:|:---:|:---:|
| Find attractions | GPT-4o + Gemini descriptions | Combine non-duplicate insights | DALL·E 3 image URLs |

This repository implements a **CrewAI multi-agent workflow** for researching tourist attractions. You provide a country, city or cities, and the number of attractions. The agents then find attractions, collect descriptions from two language models, synthesize the information, request an image for each attraction, and append structured results to an Excel workbook.

## 🧭 Table of Contents

- [How It Works](#-how-it-works)
- [The Agent Team](#-the-agent-team)
- [Technology Stack](#-technology-stack)
- [Output](#-output)
- [Repository Structure](#-repository-structure)
- [Getting Started](#-getting-started)
- [Configuration](#-configuration)
- [Run the Project](#-run-the-project)
- [Important Implementation Notes](#-important-implementation-notes)
- [Future Improvements](#-future-improvements)
- [Author](#-author)

## 🔄 How It Works

The application separates attraction discovery from detailed research and content generation.

```mermaid
flowchart TD
    U(["🧑 User input<br/>Country · City/Cities · Number"])
    A["🧭 Attraction Finder Agent<br/>CrewAI + GPT-4o"]
    B["📍 List of attraction names"]
    C["📚 Description Research Agent"]
    D1["🤖 OpenAI GPT-4o"]
    D2["✨ Google Gemini 1.5 Flash"]
    E["🧠 Analyst Agent<br/>Combine unique points"]
    F["🎨 Image Generation Agent<br/>DALL·E 3"]
    G["🖼️ Generated image URL"]
    H[("📊 Excel workbook<br/>tourist_attractions_description.xlsx")]

    U --> A --> B --> C
    C --> D1
    C --> D2
    D1 --> E
    D2 --> E
    E --> F --> G --> H
    E --> H

    classDef input fill:#dbeafe,stroke:#2563eb,color:#1e3a8a,stroke-width:2px
    classDef research fill:#ede9fe,stroke:#7c3aed,color:#4c1d95,stroke-width:2px
    classDef synthesis fill:#fef3c7,stroke:#d97706,color:#78350f,stroke-width:2px
    classDef output fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:2px

    class U,A,B input
    class C,D1,D2 research
    class E,F synthesis
    class G,H output
```

### Workflow stages

<details open>
<summary><strong>1 · Discover tourist attractions</strong></summary>

The `Tourist Attraction Finder` agent receives the requested location and target number of attractions. It is prompted to return attraction names only.

</details>

<details>
<summary><strong>2 · Collect descriptions from two models</strong></summary>

The description tool requests detailed information about each attraction from:
- **OpenAI GPT-4o**
- **Google Gemini 1.5 Flash**

The prompt asks each model for a description of approximately 2,000–2,500 characters.

</details>

<details>
<summary><strong>3 · Synthesize the findings</strong></summary>

The analyst agent combines the unique points from the two descriptions into a cohesive report and aims to avoid redundant information.

</details>

<details>
<summary><strong>4 · Generate an image URL</strong></summary>

The image-generation tool calls **DALL·E 3** with a prompt for the attraction and retrieves the returned image URL.

</details>

<details>
<summary><strong>5 · Save the results to Excel</strong></summary>

The application parses the structured result into a Pandas DataFrame. It creates the workbook when it does not exist, or reads and appends to the existing workbook when it does.

</details>

## 🤖 The Agent Team

| Agent | Responsibility | Main component |
|---|---|---|
| 🧭 Tourist Attraction Finder | Finds the requested number of attractions for a location | `finder_agent()` |
| 📚 Description Researcher | Uses the description tool to collect GPT-4o and Gemini responses | `Gather_descriptions_agent()` |
| 🧠 Tourism Analyst | Combines unique information from both model responses | `Analyst_agent()` |
| 🎨 Image Generator | Requests an attraction image and returns its URL | `Image_generate_agent()` |

The agents and their tasks are defined separately in `agents.py` and `tasks.py`. `main.py` assembles and runs the crews.

## 🧰 Technology Stack

| Technology | Purpose |
|---|---|
| Python | Application implementation |
| CrewAI | Agent and task orchestration |
| LangChain | Model integrations, prompt templates, and output parsing |
| OpenAI GPT-4o | Attraction discovery, descriptions, and image generation integration |
| Google Gemini 1.5 Flash | Independent attraction descriptions |
| DALL·E 3 | Attraction image generation |
| Pandas | Structuring and appending output data |
| OpenPyXL | Excel workbook read/write support |
| python-dotenv | Loading API credentials from environment variables |

## 📊 Output

The script writes the collected results to:

```text
tourist_attractions_description.xlsx
```

The output is intended to contain fields such as:

| Field | Description |
|---|---|
| Country | Country entered by the user |
| City | City associated with the attraction |
| Attraction Name | Tourist attraction name |
| ChatGPT Description | Description generated by GPT-4o |
| Gemini Description | Description generated by Gemini |
| Combined Unique Points | Synthesized insights from both descriptions |
| Image URL | URL returned by the image-generation API |

The precise column layout depends on the structured response returned by the agents and parsed by the script.

## 🗂️ Repository Structure

<details open>
<summary><strong>📁 Expand project files</strong></summary>

```text
Ai-agent-task-/
│
├── main.py                              # Input, crew orchestration, Excel export
├── agents.py                            # CrewAI agent definitions
├── tasks.py                             # Agent task descriptions and expected outputs
├── requirements.txt                     # Python dependencies
├── tourist_attractions_description.xlsx # Generated/updated Excel output
│
└── tools/
    ├── __init__.py
    └── tools.py                         # GPT/Gemini description and DALL·E tools
```

</details>

## 🚀 Getting Started

### Prerequisites

- Python 3.9+ (use a Python version supported by the installed dependency versions).
- OpenAI API access for GPT-4o and DALL·E 3.
- Google AI API access for Gemini.
- API billing/quotas enabled for the services you use.

### 1. Clone the repository

```bash
git clone https://github.com/bhaskar0402/Ai-agent-task-.git
cd Ai-agent-task-
```

### 2. Create and activate a virtual environment

```bash
python -m venv .venv
```

macOS / Linux:

```bash
source .venv/bin/activate
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## 🔐 Configuration

Create a `.env` file in the project root. Add your own API keys:

```dotenv
OPENAI_API_KEY=your_openai_api_key
GOOGLE_API_KEY=your_google_ai_api_key
```

**Keep API keys private.** Do not commit `.env` or paste secret values into source code. Add `.env` to `.gitignore`.

> The checked-in `.gitignore` should be reviewed to ensure it excludes `.env`, virtual environments, and local artifacts. The repository currently references `.env` loading in the Python files; no `example.env` file is present in the inspected project tree.

## ▶️ Run the Project

Start the interactive workflow:

```bash
python main.py
```

The script asks for:

```text
Enter the country Name
Enter the cities name
Enter the number of tourist attractions
```

For example, you could enter a country, a city, and `5` as the requested attraction count. The agents then process each attraction and update the Excel workbook.

## ⚠️ Important Implementation Notes

A few implementation details are worth knowing before running or extending the project:

- `main.py` creates two crews: one for attraction discovery and another for description synthesis and image generation.
- The second crew is configured with a hierarchical process and a GPT-4o manager model.
- The current script splits the attraction list using `", "` and parses the crew response with a regular expression before calling `json.loads`. This makes execution dependent on the exact output formatting from the agents.
- The image-generation tool returns a DALL·E URL. The current code stores the URL; it does not download the generated image into the repository or embed it in the Excel workbook.
- The workbook is updated after processing each attraction. Re-running the script may append the same attractions again.
- API usage may incur costs and is subject to provider rate limits and model availability.
- The listed dependencies are the repository's current `requirements.txt`; pinning tested versions would make environments more reproducible.

## 🚧 Future Improvements

Potential next steps for the project:

- Add strict structured output using Pydantic models instead of regex-based parsing.
- Add retry handling and validation for model/API responses.
- Track processed attractions to prevent duplicate Excel rows.
- Add concurrency limits and rate-limit handling for multi-attraction runs.
- Download generated images or create a browsable HTML report with image previews.
- Add a sample `.env.example` containing variable names only.
- Pin dependency versions and add automated tests.

## 👨‍💻 Author

**Bhaskar Singh Adhikari**

Repository: [Ai-agent-task-](https://github.com/bhaskar0402/Ai-agent-task-)

---

<div align="center">

**Built with Python, CrewAI, GPT-4o, Gemini, and DALL·E 3.**

</div>
