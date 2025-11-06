RQRMNTS CHECKLIST
   - Experiment with different parameters:
     - Different solvers (`liblinear`, `lbfgs`, `saga`)
     - Different regularization (`C` values: 0.1, 1.0, 10.0)
     - Different penalties (`l1`, `l2`)
   - Different preprocessing:
     - Text cleaning (lowercase, remove punctuation)
     - N-grams (bigrams, trigrams)
     - Different TF-IDF parameters (`sublinear_tf=True`, `norm='l2'`)
   - Feature selection
   - Class balancing

- Create a second model implementation with different parameters
- Compare both implementations side-by-side
- Document which parameters were changed


### Training Size Experimentation (40k, 60k, 80k)
- Train models with 40k, 60k, and 80k training samples
- Measure accuracy for each size
- Compare how training size affects:
  - Accuracy
  - Training time
  - Inference time


### PDF Report with Confusion Matrices
1. CM 4 each implementation
2. PDF Report with:
   - Description of parameters used
   - Discussion of accuracy results
   - Confusion matrices
   - Comparison tables
   - Analysis of results
