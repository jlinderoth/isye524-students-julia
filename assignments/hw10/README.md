# Homework 10: Tradeoffs, regularization, and uncertainty

Due **Monday, December 7, 2026, at 11:59 p.m. (Madison time)**.

## Files and getting started

- `hw10.ipynb`: the assignment, all numerical data, plotting helpers, and response areas. No separate data files are required.
- `README.md`: this overview; `README.html` contains the same instructions for Canvas.

Follow [Assignments and PDF Submission](https://github.com/jlinderoth/isye524-students-julia/blob/main/docs/canvas-assignment-workflow.md) for updating, copying, exporting, and backing up your work.

In VS Code, use **Tasks: Run Task** to run **ISyE 524: Update course repository**, then **ISyE 524: Start an assignment from its template**, entering **`hw10`**. Open **`student-work/hw10/hw10.ipynb`** and select the Julia 1.12 kernel. An existing working copy will not be overwritten. Later course updates do not automatically update your personal copy.

## Complete HW10

Complete all three problems:

1. **Portfolio priorities:** formulate a convex mean–variance model, plot an efficient frontier, and implement return-first priorities with explicit return-loss tolerances. Explain the effect on risk and allocations.
2. **Podracing regularization:** model two-dimensional position/velocity dynamics, compare squared and absolute thrust penalties, and examine a third penalty on changes in thrust. Report the requested metrics and plot regularization paths, trajectories, and thrust histories. Use the supplied plotting helpers.
3. **Stochastic cargo flights:** formulate and solve a two-stage MILP with advance reservations, limited reassignment, and outside contracting. Evaluate an average-demand reservation plan under the original scenarios, compute VSS and EVPI, and explain the role of information timing.

Write each requested mathematical formulation before its implementation. Use the supplied decision-variable definitions and Julia/JuMP with HiGHS from the course environment. Check solver status and solution availability before reading values. Report money to cents and label plot axes and units. All numerical instances are supplied; no external data collection is needed.

For every written part, type LaTeX mathematics in Markdown or insert a clear photograph/scan of handwritten work. Keep each answer and its reasoning together, label subparts, and do not duplicate handwritten work in typed form. Implementations belong in code cells. The notebook explains image attachments and relative paths; see [Images and handwritten work](https://github.com/jlinderoth/isye524-students-julia/blob/main/docs/assignments.md#images-and-handwritten-work).

AI tools may help debug your own code, explain syntax or error messages, and critique your work. They should not replace constructing your formulation, implementation, or written solution. End with the required **collaboration and LLM-use statement**: name collaborators and tools/models, identify the specific assistance, explain how it helped you learn, and describe how you checked it. Explicitly state if you worked alone or used no LLM.

## Submit

Run the notebook from top to bottom, check for errors, and save it with results visible. Export with the course PDF task appropriate to your TeX installation. Inspect **`submissions/hw10.pdf`**, including mathematics, tables, plots, outputs, and handwritten images. Upload that **single PDF to Gradescope** and mark which PDF pages belong to each problem. **You will not receive full marks unless you do.**

Keep a separate backup of `student-work/hw10/`, including the notebook and any external images. Git does not back up that folder.
