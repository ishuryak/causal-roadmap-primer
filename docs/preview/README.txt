CAUSAL ROADMAP: EIGHT-STEP WALKTHROUGH
URL: https://ishuryak.github.io/causal-roadmap-primer/preview/
Full reference primer: ../

This standalone walkthrough follows Susan, a fictional radiation oncology
researcher, through eight steps aligned with Causal Navigator, from defining
the clinical question and target trial to deciding whether the evidence argues
for a new randomized trial.

Edit index.html, preview.css, app.mjs and story.mjs directly. There is no build
step. app.mjs imports the shared simulation, causal-diagram and trial-argument
modules from ../ (root docs/) and stores worksheet drafts under an isolated
localStorage key. Self-test links open ../quiz/ and ../dag-quiz/. Legacy ../v2/
routes redirect here and to the root self-tests. Four scientific sketches and
three clinical ink drawings live in assets/illustrations/ (see assets/README.txt).

Step 6 links to "Different learners, the same estimate?" at estimators/index.html:
- worksheet.html traces six illustrative patients through S-, T- and X-learner fits.
- tmle.html walks through initial predictions and targeted fluctuation across the
  5,000-patient synthetic cohort.
- dml.html walks through five-fold cross-fitted AIPW and partialling out (PLR).
- guide.html#vocabulary defines the estimator terms alongside original ECA pen
  drawings, and paper.html opens the CC BY-NC-ND 4.0 meta-learner paper PDF via
  estimators/vendor/ (Mozilla PDF.js 5.4.624, Apache 2.0).
- analysis.Rmd reproduces all cohort counts, learner fits and target averages.

From the repository root:
  node tests/test_preview.mjs
  node tests/test_estimator_cousins.mjs
  python tools/serve_preview.py
Then open http://127.0.0.1:8000/preview/ .
Also run the root README test commands before publishing changes.
