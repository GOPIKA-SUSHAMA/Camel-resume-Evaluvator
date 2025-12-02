# CAMEL Resume Evaluation System  
A simple CAMEL-style (Communicative Agents for Mind Exploration) project that uses two simulated AI agents to compare resumes for an Engineering Technician role.

##  Overview
This project demonstrates:
- Multi-agent reasoning (CAMEL framework)
- Automated resume analysis
- Lightweight execution (no API keys required)
- Google Colab and local Python support

Two agents are used:
1. **Job Requirements Analyst**  
2. **Resume Evaluator**

They “communicate” and collaboratively determine which resume is more suitable.

---

##  Project Files
| File | Description |
|------|-------------|
| `main.py` | Runs the CAMEL system from terminal |
| `main.ipynb` | Google Colab notebook version |
| `agents.py` | Agent class and logic |
| `resumes.py` | Text for Resume 1 and Resume 2 |
| `requirements.txt` | Python dependencies |

---

##  How to Run (Local Python)
```bash
pip install -r requirements.txt
python main.py
```

---

##  Output Example
The system prints:
- Required job skills  
- Evaluation of Resume 1  
- Evaluation of Resume 2  
- **Final CAMEL-style decision**  

---

##  Technologies Used
- Python 3.8+
- Jupyter Notebook / Google Colab
- Lightweight rule-based simulation (no APIs)

---

## License
MIT License
