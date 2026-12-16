# Score utility
Python 3.10+; standard library only. Run from project root.
Run: python app.py
Existing checks: python checks.py
Regression: python regression_check.py (complete expected-value skeleton first)
Actual problem :A small Python utility totals dummy student scores. First student is correct, but later totals wrongly include earlier scores. Reproduce failure, inspect the accumulator, establish a regression check, then fix and submit through a pull request.

Python logic matches practiced score-accumulator debugging. No web framework, database or third-party package. Use supplied inputs and contract, not guesses. Do not replace outputs with hard-coded answers.
cause:total is not found in grep -n 'total' scores.py is not found when running the loop that is the cause
fix : we have movedd the total = 0  inside the outer for loop with same indentation of the outer and inner loop
commandes used : find . -name '*.py' -not -path './.git/*',grep -n 'total_scores' app.py scores.py,grep -n 'total' scores.py,print("ENTRY", marks, "total", total). these are the commands used in this.

