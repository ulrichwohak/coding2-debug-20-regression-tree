# Solutions (instructor key)

`git diff main..solutions` shows every fix. Two defects were seeded into `main`.

## Bug 1 -- Software / invalid scoring name (raises an error)

`GridSearchCV` is given `scoring="neg_root_mean_square_error"` (missing the `d` in
`squared`), which is not a registered scorer:

```
InvalidParameterError: The 'scoring' parameter of GridSearchCV must be a str among
{... 'neg_root_mean_squared_error' ...}. Got 'neg_root_mean_square_error' instead.
```

**Fix:** use `scoring="neg_root_mean_squared_error"`.

## Bug 2 -- Analytic / tuning on the full data (silent)

The grid search is fit with `search.fit(X, y)` -- the whole dataset, including the held-out
test rows. The test RMSE reported afterwards is therefore optimistic, because those rows
helped choose (and refit) the tree.

**Fix:** tune on the training split only: `search.fit(X_train, y_train)`.
