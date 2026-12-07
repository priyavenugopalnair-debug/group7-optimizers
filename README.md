# Group 7- Optimizers
**Why training slows down on narrow loss valleys: GD, SGD and L-BFGS on controlled ill-conditioned regression (DATA 220)**

**Team (Group 7):** Priya, Saranya, Varuna, Jyoti Priya, Sanjana

**Mid-term presentation:** Nov 2, 2026 | **Final presentation:** Mon Dec 7, 2026 (max 10 minutes)

## Research question
How does the condition number κ of the loss, the ratio of its steepest to its flattest curvature, affect how much work gradient descent (GD), stochastic gradient descent (SGD) and L-BFGS need to train a model?

**Goal:** Show how much a stretched loss valley slows SGD, and whether L-BFGS copes better.

**Domain:** Optimization for machine learning: how training algorithms behave when the loss surface is badly conditioned.

## Why it matters
A larger κ means a narrower valley: the valley is √κ times longer than it is wide. A step size that is safe for the steep walls is tiny along the flat floor, so GD needs many updates. L-BFGS estimates the curvature from its recent moves and rescales the flat direction, so it needs far fewer. (It approximates the inverse curvature; it never computes the Hessian directly.)

## What we did
- Six noise-free synthetic regression datasets, 200 rows each, with κ = 1, 3, 10, 30, 100 and 300. Only κ changes between datasets.
- Same model (linear regression, two weights, no bias), same true weights w* = (3, 2), same start w = (0, 0) and same stopping rule (full gradient norm < 1e-6) for every method.
- Methods: full-batch GD with the best fixed step 2/(λmin + λmax) (our baseline), SGD at batch sizes 16 and 200 (five seeds each, learning rate tuned on separate seeds), and L-BFGS (our own version and SciPy's L-BFGS-B, memory 10).
- Work is counted in full-gradient evaluations so all methods are compared fairly: GD updates + 1, SGD epochs, L-BFGS distinct gradient evaluations. SGD's stopping checks are reported separately.

## Results
Main comparison measure (full-gradient evaluations). SGD values are mean ± standard deviation over five seeds.

| Method | κ = 1 | κ = 3 | κ = 10 | κ = 30 | κ = 100 | κ = 300 |
|---|---|---|---|---|---|---|
| GD | 2 | 23 | 76 | 225 | 747 | 2,239 |
| SGD, batch 16 (epochs) | 1.6 ± 0.5 | 2.2 ± 0.4 | 5.4 ± 0.5 | 14.6 ± 0.5 | 42.6 ± 3.0 | 124.4 ± 24.1 |
| SGD, full batch (epochs) | 1 | 22 | 76 | 170 | 517 | 1,386 |
| L-BFGS (ours) | 3 | 7 | 7 | 8 | 10 | 11 |
| L-BFGS (SciPy) | 3 | 7 | 7 | 7 | 8 | 9 |

- GD needs 1, 22, 75, 224, 746 and 2,238 updates, matching the theory prediction at every κ.
- At κ = 100, batch-16 SGD takes 42.6 epochs, or 86.2 full-gradient units including its stopping checks.
- Batch-200 SGD is full-batch GD with a tuned step: its 517 updates vs GD's 746 at κ = 100 come from the step size (1.9 vs 1.9802), not from sampling.
- L-BFGS needs 5 iterations at every κ ≥ 30.
- **Checked:** Sanjana independently reran all 30 method–κ rows and all 60 SGD reporting runs at the saved rates and seeds. Every row matched, and all runs met the stopping tolerance. The learning-rate tuning grid was not rerun.

**Answer to the goal:** a stretched valley slows GD and SGD a lot, while L-BFGS copes much better because it uses curvature.

**Limits:** noise-free data, two parameters, one shared starting point, full-batch L-BFGS, SGD tested only at batch sizes 16 and 200 with constant tuned learning rates. These exact counts do not carry over to neural networks.

**Next steps:** test noisy data, higher-dimensional models and more batch sizes.

## Data
All datasets follow y = 3·x1 + 2·x2 with no noise. They are synthetic, generated with AI assistance, and contain no real observations. The Hessian is diag(1, 1/κ).

| File | κ | Location |
|---|---|---|
| `round_k1.csv` | 1 | `data/` |
| `synthetic_k3.csv` | 3 | `notebooks/varuna_final_work/datasets_for_review/` |
| `moderate_k10.csv` | 10 | `data/` |
| `synthetic_k30.csv` | 30 | `notebooks/varuna_final_work/datasets_for_review/` |
| `narrow_k100.csv` | 100 | `data/` |
| `synthetic_k300.csv` | 300 | `notebooks/varuna_final_work/datasets_for_review/` |

`notebooks/varuna_final_work/generate_datasets.py` creates all six datasets; run it to regenerate them.

## Shared setup
- Features: `x1`, `x2` only (ignore `sample_id`). No bias term.
- Start: w = (0, 0)
- Loss: ½ · mean((prediction − y)²)
- Gradient: Xᵀ(Xw − y)/n. Hessian: XᵀX/n = diag(1, 1/κ)
- Stop: full gradient norm < 1e-6
- GD step size: 2 / (λmin + λmax)

## Repo structure
```
data/        original datasets for κ = 1, 10, 100 (do not edit)
notebooks/   one notebook per person, plus:
  jyoti_final_work/    results CSVs for all six κ, SGD learning-rate grid, per-seed SGD runs, figure script
  varuna_final_work/   dataset generator, κ = 3, 30, 300 datasets, dataset checks, κ geometry figure
slides/      each person's slides and the final deck
report/      each person's report section, figures and the final report
README.md    this file
TASKS.md     tasks, deadlines and rubric checklist
```

## Final deliverables
| What | File |
|---|---|
| Final presentation deck (12 slides) | [`slides/Group 7.pptx`](slides/Group%207.pptx) · PDF: [`slides/Group 7_slides.pdf`](slides/Group%207_slides.pdf) |
| Final report (double column, 5 pages plus references) | [`report/Group 7.docx`](report/Group%207.docx) · PDF: [`report/Group 7.pdf`](report/Group%207.pdf) |
| Checked results (all six κ) | [`notebooks/jyoti_final_work/jyoti_results_six_kappa.csv`](notebooks/jyoti_final_work/jyoti_results_six_kappa.csv) |

## Who did what
| Person | Part |
|---|---|
| Priya | Slides 1–3 (intro, goal, problem, κ pictures), report introduction and abstract, README, merging pull requests and uploading the final files |
| Varuna | Slides 4–5 (κ and valley shape, data and metrics), datasets for κ = 3, 30, 300, methods |
| Saranya | Slides 6 and 8 (related work and gap, how L-BFGS uses curvature), related-works section, L-BFGS path data |
| Jyoti Priya | Slides 7 and 9 (why GD slows, our approach), GD, SGD and L-BFGS runs, methods |
| Sanjana | Slides 10–11 (results, conclusion), results and conclusions section, independent check of all results, timing |

## How to add your work (GitHub Desktop)
1. Click **Fetch origin**, then **Pull origin** to get the latest changes.
2. Put your files in the folders above (**Repository → Show in Finder** opens the repo folder). Use your own name in file names and avoid spaces.
3. Tick your files under **Changes**. **Untick `.DS_Store`** if it appears.
4. Write a short message in **Summary** and click **Commit**.
5. Click **Push origin**, then check on github.com that your files appear.

If you see **"Newer commits on remote"**: click **Fetch**, then **Pull origin**, then **Push origin** again. If you see a merge conflict, don't force anything; tell the team which file it names.

## How to run a notebook
1. Pull the latest changes in GitHub Desktop.
2. Go to colab.research.google.com → **File → Upload notebook** and choose the `.ipynb`.
3. Upload the CSVs it needs (from `data/` and `notebooks/varuna_final_work/datasets_for_review/`) in the Files panel.
4. Run all cells (**Runtime → Run all**).

## Working rules
- Pull before you start, push when you finish.
- Edit only your own files.
- Never change files in `data/`.
- Run all cells before pushing a notebook so the outputs are saved.
- Label any number that has not been checked as "preliminary". (All final results have been checked.)

## Acknowledgments
We used Claude, an AI assistant made by Anthropic, to help with parts of our code, check calculations, and edit our report and slides. The team designed the study, ran the experiments and checked all results.
