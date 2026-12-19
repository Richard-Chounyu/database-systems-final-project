# Database Systems | Fall 2026

Qiang Zhou and Daisy Zhao · CSCI-GA.2433-001

## Project files

Each ZIP preserves the folder layout of the corresponding submission.

| Part | File | Contents |
| --- | --- | --- |
| I | [Insurance model](zhou_zhao_p1_su26.zip) | Enterprise data model and editable diagram |
| II | [Logical design](zhou_zhao_p2_su26.zip) | SQL schema, data collection and validation |
| III | [Physical database and models](zhou_zhao_p3_su26.zip) | PostgreSQL, CDC PLACES data, training scripts and evaluation |
| IV | [Final application and report](zhou_zhao_final-project_fa26.zip) | Python source, model inputs, Word report, diagrams and test screenshots |

## Run Part IV

Download and extract the Part IV ZIP. Open a terminal in its app directory with Python 3.11–3.13.

    python -m pip install -r requirements.txt
    python verify.py
    python app.py

The demo uses SQLite and includes the data needed to run offline after installation. For the optional PostgreSQL setup, see app/README.md. Use fictional customers only. County estimates are for regional planning.
