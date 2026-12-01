Steps 1 and 2 are done in terminal (inside or outside VScode)

# 1. Create a folder and always version control it (it will help following what the agent is doing). Remember to replace the path to the folder with your own path!

```Shell
mkdir /c/Users/adm-cyril/Downloads/MelsIceCream
cd /c/Users/adm-cyril/Downloads/MelsIceCream
git init
```

*Note*: below are snippets of instructions and prompts - complete them replacing [...] by something meaningful given the IceCream dataset we previously analyzed.

# 2. Create your context files for the agent

## Specification

The specification file is for both the agents and humans, describing what the program should do.

```Shell
touch SPEC.md  
cat >> SPEC.md <<'EOF'
# Overview
This repository is hosting a python code for regresion analyses and prediction based on those models. The workflow [...].  

# Workflow

## Input
A csv file with ice cream count and temperatures

[...]

# Required behaviour
- The original input must not be modified.
- Missing values must be excluded.
[...]

EOF
cp /c/Users/adm-cyril/Downloads/ReproducibleQuantitativeDataScience/01-data/provenance/MelsIceCreamHabits.csv /c/Users/adm-cyril/Downloads/MelsIceCream/data.csv
```

## Agent instructions

The agent file gives instructions on how to structure the program on disk.

```Shell
touch AGENT.md  
cat >> AGENT.md <<'EOF'
# Agent instructions

## Repository structure

- Source code is under `src/`.
- Tests are under `tests/`.
- Instructions (README) is at the root`.

## Testing

- Use `pytest`.
- Name test files `test_<module>.py`.
- Prefer parametrized tests for related cases.
- Use `numpy.testing.assert_allclose` for numerical arrays.
- Every bug fix must include a regression test.
EOF
```

Git commit your new files.

# 3. Next, make a plan (in VS code)

In VScode, make sure youare now inside the new repository (file --> Open folder). Use the plan mode (bottom right, 'in' the chat box among 'agent', 'chat', 'plan'), and the model you want (you can choose).

In case you cannot see the option to switch to plan mode, you need to trust the reporsitory you made. Press 'Ctrl+Shift+P' and type 'Workspaces:Manage Workspace Trust'. Then select to trust the repository/folder you made above.


We are using Melanies' ice cream count to fit different regression models.

1. add SPEC.md and AGENT.md to the context
2. prompt to make a plan
   ```Plain
   Make an analysis workflow to analyse the MelsIceCreamHabits.csv - let's call it IceCreamRegression.py. I want [...]. Git commit once finished.
   ```
3. Answer questions, add things that 'may' be needed to good programing and coding.
4. Execute the plan and git add/commit.
5. Add testing.
   ```Plain
   Generate unit tests for IceCreamRegression.py we just completed. [...]. Use the pytest testing framework. Git commit once finished.
6. Finalize the tests by running the analysis; use the agent to figure out how to run it if you need to. 

# 4. Add independent testing

**Start a new chat in agent or plan mode** (removes in context learning). **Should you use a different model?**

New prompt:

```Plain
Act as an independent test engineer. Read SPEC.md and inspect the implementation, but do not assume the implementation is correct. Identify missing behaviours, boundary cases, invalid inputs, and assumptions not currently tested. Add tests that would reveal plausible implementation defects. [...]. Git commit once finished.
```

# 5. Use git history to check what happens
