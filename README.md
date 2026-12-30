# Database Interaction Using a Large Language Model

Ask a database questions in plain English and get the answer, with no SQL knowledge needed. This Streamlit web app sends your question to **Google Gemini**, which writes the SQL query. The app then runs that query on a SQLite database and shows the results.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

## Example

> **You ask:** Which patients were treated by Dr. Smith?
>
> **Gemini writes:** `SELECT * FROM PATIENT WHERE DOCTOR = "Dr. Smith";`
>
> **The app shows:** every matching patient record

## How it works

1. You type a question into the web app.
2. The question goes to Gemini together with a prompt. The prompt describes the table and gives a few example questions with the SQL they need.
3. Gemini replies with one SQL query.
4. The app runs the query on `hospital.db` with SQLite and displays each row.

## Sample databases

| File | Table | Columns | Rows |
|---|---|---|---|
| `hospital.db` | `PATIENT` | `NAME`, `AGE`, `ADDRESS`, `TREATMENT`, `DOCTOR`, `FEE` | 22 |
| `student.db` | `STUDENT` | `NAME`, `CLASS`, `DEPARTMENT`, `CGPA` | 17 |

`sql.py` and `sql1.py` are the scripts that create the sample databases.

## Run it

You need Python 3.9 or later and a Google Gemini API key, which you can create in [Google AI Studio](https://aistudio.google.com/apikey).

```bash
git clone https://github.com/SNitinChowdary/Database-Interaction-Using-Large-Language-Model.git
cd Database-Interaction-Using-Large-Language-Model
pip install -r requirements.txt
```

Put your key in the `.env` file:

```
GOOGLE_API_KEY="your-key-here"
```

Then start the app:

```bash
streamlit run main.py
```

Open the address Streamlit shows, usually http://localhost:8501.

> **Keep your key private.** Never commit a real key to GitHub. Keep the placeholder in the repository and your real key only on your own computer.

## Notes

- The app calls the `gemini-pro` model. If that model is no longer available for your key, change the model name in `main.py` to a current Gemini model.
- To ask about students instead of patients, point `main.py` at `student.db` and update the table description in the prompt.

## Built with

Python · Streamlit · Google Gemini (`google-generativeai`) · SQLite · python-dotenv
