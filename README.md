
# AI Healthcare Trend Researcher

An AI-powered research and blog-writing project built with **CrewAI**. It uses two AI agents to research an emerging technology trend and turn the findings into a readable Markdown article.



The included example explores **AI in healthcare**, with a focus on Explainable AI (XAI) and Responsible AI.

## Features

- Uses a **Senior Researcher** agent to investigate a given topic.
- Uses a **Writer** agent to create an engaging article from the research.
- Uses a Serper search tool for web research.
- Uses Google Gemini (`gemini-1.5-flash`) as the language model.
- Runs the research and writing tasks sequentially.
- Saves the generated article to `new-blog-post.md`.

## Project structure
```
ai-healthcare-trend-researcher/
├── agents.py           # Defines the researcher and writer agents
├── tasks.py            # Defines the research and writing tasks
├── tools.py            # Configures the Serper search tool
├── crew.py             # Creates and runs the CrewAI crew
├── requirements.txt    # Python dependencies
├── new-blog-post.md    # Example generated article
├── .env.example        # Environment variable template
├── .gitignore          # Files Git should ignore
└── README.md           # Project documentation
```

## Requirements

- Python (use a version compatible with the pinned CrewAI and dependency versions in `requirements.txt`; Python 3.10 is a reasonable starting point)
- A Google AI API key
- A Serper API key

## Setup and installation

1. **Clone the repository**
   ```
   git clone https://github.com/YOUR-USERNAME/ai-healthcare-trend-researcher.git
   cd ai-healthcare-trend-researcher
   ```
2. **Create and activate a virtual environment**

   Windows PowerShell:
   ```
   python -m venv venv
   .\venv\Scripts\Activate.ps1
   ```
   macOS/Linux:
   ```
   python3 -m venv venv
   source venv/bin/activate
   ```
3. **Install dependencies**
   ```
   pip install -r requirements.txt
   ```
4. **Configure API keys**

   Copy `.env.example` to `.env` and add your own keys:
   ```
   GOOGLE_API_KEY=your_google_api_key_here
   SERPER_API_KEY=your_serper_api_key_here
   ```
   Keep `.env` private. Never commit API keys or upload them to GitHub.
5. **Run the project**
   ```
   python crew.py
   ```
   The current topic is set in `crew.py`:
   ```
   result = crew.kickoff(inputs={'topic': 'AI in healthcare'})
   ```
   Change the topic text to research a different subject. The writing task is configured to save its output in `new-blog-post.md`.

## How it works

1. `tools.py` loads environment variables and initializes `SerperDevTool`.
2. `agents.py` configures the Gemini language model and defines the Senior Researcher and Writer agents.
3. `tasks.py` defines the research task and the article-writing task.
4. `crew.py` combines the agents and tasks in a sequential CrewAI workflow, then starts execution with the selected topic.

## Output

The project generates a Markdown article in `new-blog-post.md`. An example output about Explainable AI and Responsible AI in healthcare is included in this repository.

## Important notes

- The API keys are required for live execution and are not included in this repository.
- `requirements.txt` contains pinned dependency versions from the supplied project environment. If installation fails, check the Python version and package compatibility.
- The included article is an example output; generated research should be reviewed and fact-checked before publication.

## Future improvements

- Accept the research topic from command-line arguments instead of editing `crew.py`.
- Add error handling for missing API keys and failed search requests.
- Add automated tests and logging.
- Add source links and citations to the generated article.

## License

No license has been specified yet. Add a license file before permitting reuse of this project.
