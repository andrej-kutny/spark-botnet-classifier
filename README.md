# Parallel Logistic Regression Botnet Classifier with Apache Spark

Logistic regression trained with gradient descent, parallelized on Spark RDDs (`textFile`, `map`, `flatMap`,
`reduce`, `reduceByKey`, `count` only), to classify network traffic as normal or botnet.
Includes 10-fold cross-validation and a study of workers, partitions and RDD caching on a 1M-row dataset.

Practical assessment task of **Massively Parallel Machine Learning**, taught by Prof. Alberto Mozo
(Computer Systems Department, Universidad Politécnica de Madrid), part of the EIT Digital Master School
Master's Programme in Digital Innovation: Data Science.

## Contents

| File | What |
|---|---|
| [1-parallel-logistic-regression.ipynb](1-parallel-logistic-regression.ipynb) | `readFile`, `normalize`, `train`, `predict`, `accuracy` |
| [2-cross-validation.ipynb](2-cross-validation.ipynb) | K-fold cross-validation, reading the file only once |
| [3-experiments.ipynb](3-experiments.ipynb) | Hyperparameters, speedup, caching strategies, partitions, workers |
| [docs/](docs/) | Assignment statement |
| `data/` | Dataset (not committed, see below) |

## Running

Requires Python 3 and Java (for Spark):

```bash
pip install -r requirements.txt
```

Put `botnet_tot_syn_l.csv` (from the course Moodle, ~280 MB, 11 features + label, no header) in `data/`
and run the notebooks from the repository root.

## License

Code: [MIT](LICENSE). The assignment statement in `docs/` belongs to its authors at UPM.
