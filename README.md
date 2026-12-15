# AI Python Journey

**Python fundamentals → Gemini apps → a full-stack feedback analyzer**

Learning notes and hands-on exercises from the **Codebasics Python Crash Course for AI**, with practice notebooks for revisiting the fundamentals.

[Learning roadmap](#learning-roadmap) · [Practice notebooks](#practice-notebooks) · [Run locally](#run-locally) · [Capstone](#capstone-customer-feedback-analyzer) · [Quick revision](#quick-revision)

## Learning roadmap

| Lesson | Open | What to revise |
|---|---|---|
| 01 | [Data types & loops](1_datatypes_functions/datatypes_and_for_loop.ipynb) | Lists, dictionaries, indexing and iteration |
| 02 | [Functions](2_functions/functions.ipynb) | Parameters, return values and reusable calculations |
| 03 | [Classes](3_classes_overview/classes.ipynb) | Objects, instance attributes, methods and Pydantic models |
| 04 | [Calling Gemini](4_call_llm/simple_llm_call.ipynb) | SDK client, prompt construction and recipe generation |
| 05 | [Error handling](5_error_handling/error_handling.ipynb) | Reading tracebacks and handling failures |
| 06 | [Chatbot memory](6_chatbot_memory/chatbot.ipynb) | Send prior conversation turns with the next prompt |
| 07 | [Structured output](7_structured_output/structured_output.ipynb) | Pydantic schemas and parsed JSON responses |
| 08 | [Files](8_files/files.ipynb) | Read text into prompts and save JSON output |
| 09 | [Calling APIs](9_calling_apis/calling_apis.ipynb) | Use live exchange-rate data in a model prompt |
| 10 | [FastAPI](10_fastapi/README.md) | GET routes, POST requests and a sentiment endpoint |
| 11 | [SQLite](11_databases/sqlite_basics.ipynb) | Connect, write, commit and query |
| 12 | [Feedback Analyzer](12_project_feedback_analyzer/README.md) | Combine Streamlit, FastAPI, Gemini and SQLite |

## Practice notebooks

| Exercise | Practice | Check your result |
|---|---|---|
| [Student Performance Tracker](Exercise1.ipynb) | Nested loops, a dictionary of averages and a running maximum | Sneha tops with 95.00. Class average is 72.87. |
| [Chai Bill Calculator](exercise2.ipynb) | Functions, `*args`, `**kwargs` and percentage discounts | Outputs are `30`, `55`, `58.5` and `72.0`. The last order costs ₹90 before 20% off. |
| [YouTube Channel](exercise3.ipynb) | `__init__`, `self` and independent object state | Three subscribes and one unsubscribe leave 2 subscribers. A second object starts at 0. |

## Run locally

```bash
git clone https://github.com/udayrastogi0531/AI-Python-Jrny.git
cd AI-Python-Jrny
```

**Notebooks.** Open an `.ipynb` file in VS Code with the Python and Jupyter extensions, or open it in Jupyter or Colab. Select a Python kernel and run the cells from top to bottom. Start with the three practice notebooks for exercises that require no API key. For Gemini notebooks, follow the key setup in the notebook and install any packages in the active kernel.

**Environment.** For the Gemini scripts, copy [sample.env](sample.env) to a local `.env` and set `GOOGLE_API_KEY`. For the capstone, use its own [sample.env](12_project_feedback_analyzer/sample.env) inside that directory. Keep actual keys in your local environment.

**Streamlit demos.** From the repository root, install the dependencies in your active Python environment and run either demo.

```bash
python -m pip install streamlit google-genai python-dotenv
python -m streamlit run 4_call_llm/app.py
# Or run the chatbot
python -m streamlit run 6_chatbot_memory/app.py
```

**FastAPI lesson.** With `uv` installed and the Gemini key configured, run these commands from the repository root. The lesson declares Python 3.14 or newer.

```bash
cd 10_fastapi
uv sync --locked
uv run fastapi dev main.py
```

Open [Swagger UI](http://127.0.0.1:8000/docs) to try `GET /margin` or send `{"text":"Fast delivery and good food."}` to `POST /sentiment`.

## Capstone: Customer Feedback Analyzer

Paste one review per line into Streamlit. The dashboard sends each review to FastAPI at `POST /analyze`. Gemini returns a sentiment label, a score and a theme using a Pydantic response schema. The dashboard displays individual results and summary metrics. **Save to database** writes the results to SQLite, and **Saved history** reads them back.

| Component | Role |
|---|---|
| [app.py](12_project_feedback_analyzer/app.py) | Review input, HTTP requests, results and summary |
| [api.py](12_project_feedback_analyzer/api.py) | FastAPI route and Gemini response schema |
| [database.py](12_project_feedback_analyzer/database.py) | SQLite initialization, writes and history queries |
| [sample_reviews.txt](12_project_feedback_analyzer/sample_reviews.txt) | Sample input for a local run |

Run the backend and dashboard in **two terminals**, both from the capstone directory. Stop the standalone FastAPI lesson first if it is using port 8000. The capstone declares Python 3.12 or newer.

```bash
# Terminal 1
cd 12_project_feedback_analyzer
uv sync --locked
uv run fastapi dev api.py
```

```bash
# Terminal 2
cd 12_project_feedback_analyzer
uv run streamlit run app.py
```

## Quick revision

| Topic | Remember | Try from memory |
|---|---|---|
| Loops | `.items()` gives key-value pairs. Reset an accumulator inside the outer loop when each item needs its own total. | Calculate one student's average, then extend the loop to all students. |
| Functions | `*args` collects extra positional values into a tuple. `**kwargs` collects named values into a dictionary. `return` gives the result to the caller. | Calculate a bill with two add-ons and a 10% discount. |
| Classes | `self` refers to the object receiving the method call. `__init__` initializes that object's attributes. | Create two channels and predict both counts after changing one. |
| LLM calls | `genai.Client()` creates the client. `generate_content(...)` sends the prompt. `response.text` reads the generated text. | Sketch the recipe request from inputs to returned text. |
| Errors | Read the final traceback line for the exception type and message, then inspect the referenced code. | Try an invalid input and trace where it fails. |
| Memory | The chatbot keeps turns in a list in Streamlit session state and sends that list with each request. | Clear the history and observe what context the next request contains. |
| Structured output | A schema defines expected fields and types. Business rules such as score limits need explicit constraints if strict validation is required. | Define a review result with sentiment, score and theme. |
| Files & APIs | Read local text with a context manager. Use HTTP requests for live data and inspect the response before using it. | Trace an exchange rate from the HTTP response to the model prompt. |
| FastAPI & SQLite | A route accepts a request and returns a response. A database transaction persists writes when committed. | Trace one review from Streamlit to the backend and into saved history. |

### When a demo fails

- **Import error** — Check that the terminal or notebook uses the same Python environment where dependencies were installed.
- **Gemini request fails** — Check the key, the model specified by that example and whether the model is available to your account.
- **Dashboard cannot reach the API** — Confirm the capstone backend is running at `127.0.0.1:8000` and try `POST /analyze` in Swagger UI.
- **History is empty** — Run an analysis, then click **Save to database** from the dashboard.

## Credits

Course material and lesson examples are from **Codebasics**. Personal practice and revision notes are maintained by [Uday Prakash Rastogi](https://github.com/udayrastogi0531).
