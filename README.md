# CICD_Simple

ruff check .   
check code quality

check up test coverage
pytest --cov=calculator

require test coverage to be at least 80%
pytest --cov=calculator --cov-fail-under=80

lint: check statical code quality and format
common tools: 
    ruff check .
    flake8 .


coverage: how many code are tested?




## name history
The term comes from the Unix program lint, developed at Bell Labs in the 1970s to analyze C source code and find suspicious constructs and programming errors.
The name is metaphorical:
lint = small bits of fluff/dust on clothing
code lint = small problems or “dirt” in your code
From this came:
lint — check code for problems
linter — a tool that performs linting
linting — the process of checking code
