\# Brain Age Prediction with a Custom Gaussian Process



A regression project from ETH Zurich's \*Advanced Machine Learning\* course focused on predicting brain age from noisy, incomplete, and heavily perturbed MRI features.



> \*\*Code availability:\*\* Full source code is kept in a private repository to respect course academic integrity guidelines. \*\*Code is available upon request\*\*



\---



\## Project Highlight: From-Scratch Gaussian Process



Rather than relying on a blackbox regression library, the centerpiece of this project is a \*\*Gaussian Process (GP) model written from scratch\*\* in NumPy and SciPy.



At a high level, a Gaussian Process learns a smooth, flexible relationship between features and the target, and adapts naturally to small or medium tabular datasets where capturing uncertainty and smooth curves matters. Implementation:



\* \*\*Combining local and global trends:\*\* Each model blends a smooth similarity function (comparing how close two scans look in feature space) with a linear trend, allowing it to capture both subtle patterns and broad age progression.

\* \*\*Exact, stable math:\*\* Instead of inverting large matrices directly (which is slow and prone to rounding errors) the model uses Cholesky decomposition to solve the underlying equations cleanly and stably.

\* \*\*Derived gradients for optimization:\*\* Tuning a GP requires repeatedly adjusting internal parameters to find the best fit. Rather than letting an optimizer estimate slopes through slow trial and error, the exact calculus (analytical gradients) is coded directly, making training faster and more reliable.

\* \*\*Adaptive feature sensitivity:\*\* Features are not all equally useful. The implementation supports three levels of flexibility: a single shared scale across all features, grouped scales for tiers of similarly informative features, and individual scales per feature paired with regularization so the more flexible models don't overfit to noise.



\---



\## Supporting Pipeline Overview



The MRI dataset included missing values, redundant columns, and severe perturbations. The model is an end-to-end pipeline designed to handle messy real world inputs without leaking information across validation splits:



\* \*\*Missing data:\*\* Extreme infinities and sparse or uninformative columns are filtered out. Remaining values are mapped onto a consistent, bell curve scale so skewed features behave predictably, and gaps are filled using statistics learned strictly inside each training fold.

\* \*\*Outliers:\*\* Extreme training points are trimmed and borderline outliers are pulled back toward the main distribution along the dataset's dominant directions.

\* \*\*Feature reduction:\*\* Near-duplicate columns are pruned to cut down redundancy, and the model focuses on the subset of features most strongly tied to age, softly weighted by relevance.

\* \*\*Validation:\*\* Every preprocessing and modeling step is refitted from scratch inside each cross-validation fold. Models are evaluated primarily on training examples that resemble the distribution of unseen test data, and a small set of diverse GP variants are blended using learned positive weights for steadier predictions.



\---



\## Tech Stack



\* \*\*Python\*\*

\* \*\*NumPy, SciPy\*\*: custom GP math, linear algebra solvers, and optimization

\* \*\*pandas\*\*: data handling

\* \*\*scikit-learn\*\*: cross-validation splits and preprocessing utilities



\---



\## Results



\* Final evaluation metric: \*\*R² score\*\* \*(0.771)\*

