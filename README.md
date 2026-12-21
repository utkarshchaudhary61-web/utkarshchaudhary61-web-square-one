# My Details

**Name:** Utkarsh Chaudhary  
**Roll No.:** 260150058  
**Department:** Data Science and AI

# Brief Overview of My Project (Square One — Task 1)

**What is the main structure of my code?**

My notebook is divided into sections from top to bottom, with each section handling a single task. For example, Section 2 deals with data cleaning and curation. The seed for K-fold partitioning and random numbers is set to `42`, and 5-fold cross-validation MAE is computed to evaluate the models.

**How were training and test data analyzed and curated?**

During the first day of my project, I used SQL in SQLite Online to inspect the data and try fixing issues in `white_elo`, `black_elo`, `time_control`, and `result`. Soon I realized manual edits were not reproducible, so I shifted from SQL to `pandas` to clean the data programmatically using mapping functions.

`num_moves` was recomputed from the `moves_uci` column as `(plies + 1) // 2`, and duplicate `game_id` entries were merged in `pandas` by keeping the best available value for each field (longest UCI sequence, ply-matched SAN sequence, known result, most specific time control, and valid Elo). Missing or mislabeled checkmate entries in `result` were also recovered using the `moves_san` column (`#` ending combined with ply parity).

**How was the coding of the actual model done?**

The initial data cleaning and curation code was almost fully written by me, with help from external tools for cleaning `moves_san`. I built roughly half of the feature engineering myself, reaching an intermediate MAE score of `164.53714`, and then used Gemini to help design additional features and build the final two-stage assemble (LightGBM and CatBoost) to improve the MAE further.