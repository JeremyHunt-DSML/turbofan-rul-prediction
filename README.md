# Predicting Remaining Useful Life for Jet Engines

[![Open in nbviewer](https://img.shields.io/badge/Open%20in-nbviewer-orange?logo=jupyter)](https://nbviewer.org/github/JeremyHunt-DSML/turbofan-rul-prediction/blob/main/cmapss_rul_prediction.ipynb)

### Keeping Engines on the Wing with the NASA C-MAPSS Turbofan Dataset

**Our tuned Random Forest cut dangerously late predictions from 30 engines to 19 out of 100. For the engines closest to failure, it cut them from 19 to 5.**

Every jet engine is constantly streaming sensor data, and every airline maintenance planner is asking the same question: how many more good flights does this thing have before it needs to come off the wing? This project answers it. It takes an engine's sensor history and predicts its Remaining Useful Life (RUL) in operating cycles, so maintenance can be scheduled around actual wear instead of a blanket calendar.

---

## 🧩 The Problem (and the Plot Twist)

Maintenance traditionally comes in two flavors. Run it until the wheels fall off (not an option when it's bolted to an airplane), or replace parts on a fixed schedule whether they need it or not - like swapping your car's brakes every 30,000 miles no matter how much pad is left. Predictive maintenance is the third option: let the sensors tell you which engines are actually degrading.

The first wrinkle showed up in the target itself. A brand-new engine and a 50-cycle-old engine look identical to the sensors, because neither has started its death spiral yet. Asking a model to tell RUL=300 from RUL=150 is asking it to hallucinate. The fix, standard in the literature, was capping RUL at 125 cycles so the model only predicts once wear is actually observable.

The bigger twist came at the end when we saw that all ten of the top features were rolling averages, so smoothing seemed to have stolen the spotlight. But when we pulled them away, Random Forest barely noticed, and the smoothing turned out to be little more than an afterthought. **Switching models cut error about 15%; the rolling features added about 3% at most.**

## 🛠️ Skills & Technologies

- **Language:** Python
- **Libraries:** pandas, NumPy, scikit-learn, XGBoost, matplotlib, seaborn
- **Supervised Learning:** Linear Regression (baseline), Random Forest (primary), XGBoost (comparison)
- **Feature Engineering:** capped piecewise-linear RUL target, 5-cycle rolling means and rolling standard deviations per sensor, near-constant sensor screening
- **Workflow:** grouped cross-validation (`GroupKFold`) so no engine's cycles leak across folds, hyperparameter grid search, NASA's asymmetric scoring function alongside RMSE, MAE, and R²

## 📊 What the Model Found

Three models, graded on 100 held-out test engines at NASA's exact cutoff points (with true RUL capped at 125 to match the training target, which affects 11 of the 100 engines):

| Model | RMSE | MAE | NASA Score | R² | Late Calls |
| --- | --- | --- | --- | --- | --- |
| Linear Regression (baseline) | 20.87 | 16.44 | 1293 | 0.729 | 30 / 100 |
| **Random Forest (tuned)** | **17.04** | **11.90** | **820** | **0.819** | **19 / 100** |
| XGBoost (tuned) | 17.73 | 12.63 | 893 | 0.804 | 20 / 100 |

The tuned Random Forest cut RMSE by 18% and MAE by 28% versus the baseline, landing within about 12 cycles of an engine's true remaining life on average.

**The number that matters most is the NASA score.** It punishes late predictions (claiming an engine has more life than it does) far harder than early ones, because a late call means a failing engine stays on an airplane. That score dropped 37%, and dangerously optimistic predictions (overestimating by more than 15 cycles) fell from 30 engines to 19. **For the engines within 50 cycles of failure, they fell from 19 to 5** - and those are the ones you really don't want to be wrong about. The model didn't just get more accurate - it got safer.

The sensors doing the talking (especially s_4 and s_11) were the same ones flagged back in the correlation analysis, so the exploratory work and the final model tell the same story.

## 💡 The Business Takeaway

Maintenance, repair, and overhaul is one of the biggest line items in commercial aviation, and engine work is the priciest slice. A model that safely extends time-on-wing - or flags an engine on its last legs before a plane full of passengers gets stranded on the tarmac - is worth millions to airline maintenance organizations, to engine makers like GE and Rolls-Royce who carry the maintenance risk under "power by the hour" contracts, and to the MRO shops doing the work.

The engineering lesson travels well beyond jet engines: a feature importance chart tells you what the model liked, not what it needed. Before giving something the credit, take it away and see what breaks.

## 🚦 Is It Production-Ready?

Honest answer: not as a standalone system, but yes as a decision-support tool. It gives maintenance planners a solid gauge to reference when building schedules, with humans still running the show.

A few things stand between this and a real hangar:

- **The data is simulated.** C-MAPSS is a high-fidelity simulation, which sidesteps privacy concerns but means nobody should make real maintenance calls with it until it's validated against actual fleet data.
- **Young engines are a blind spot.** For engines at or above the 125-cycle cap, the sensors haven't started whispering about wear yet, so a high prediction should be read as "at least 125 cycles left," not an exact number.
- **Mid-life engines are the weak spot.** Engines with 51-100 cycles left are 34 of the 100 test engines but 13 of the 19 late calls, so that's where a planner should double-check the model.
- **Automation complacency is a real risk.** As the model earns trust, the temptation to stop second-guessing it grows - which is exactly when a safety-critical system needs people paying attention.

Next steps would be prediction intervals so planners can see the model's confidence, and a monitoring plan to catch drift once it's live.

## 📁 What's in Here

- `cmapss_rul_prediction.ipynb` - the full notebook: data acquisition, EDA, target engineering, feature engineering, modeling, evaluation, and feature importance, with commentary throughout
- `project_writeup.pdf` - the formal project writeup
- `project_presentation.pdf` - the project presentation deck (the `.pptx` version, with speaker notes, is here too)
- `requirements.txt` - Python packages

## ▶️ Run It

```bash
pip install -r requirements.txt
jupyter notebook cmapss_rul_prediction.ipynb   # Run All
```

The first run downloads the three FD001 files from a public GitHub mirror into `data/`. The whole notebook takes a few minutes. Different library versions or machines can nudge the scores slightly, mostly for XGBoost (its test RMSE moved by about 0.3 cycles in our reruns).

## 📦 Data

[NASA C-MAPSS Turbofan Engine Degradation Simulation](https://www.nasa.gov/intelligent-systems-division/discovery-and-systems-health/pcoe/pcoe-data-set-repository/) from NASA's Prognostics Center of Excellence (Saxena & Goebel, 2008). This project uses the FD001 subset: 100 training engines run to failure (20,631 cycle-level records), 100 test engines cut off at random points before failure, and a ground-truth RUL file for grading. Each record carries 3 operational settings and 21 sensor readings. The notebook downloads the files automatically on first run, so it's plug-and-play.

---

*Built end-to-end in Python.*
