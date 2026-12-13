# Why cross-validation

One 80/20 split can be lucky. Five-fold cross-validation trains five times, each time holding out a different fifth,
and reports the average and the spread. If two models differ by less than the spread, treat them as equal and pick the
simpler one.

Rules for a fair comparison:
1. Same folds for every model (`StratifiedKFold(..., random_state=42)`).
2. Preprocessing inside the pipeline, so nothing learns from the held-out fold.
3. Tune on the training rows only. Use the test rows once, at the end, for the chosen model.
4. Choose the metric before you look at the results.
