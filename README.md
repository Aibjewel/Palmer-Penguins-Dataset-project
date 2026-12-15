# Palmer Penguins

This started as my COMP 5500 class project. I wanted to see if four measurements (bill length, bill depth, flipper length, and body mass) were enough to tell penguin species apart. I also tried a separate classification question: how well can those measurements predict the recorded sex label?

The notebook goes through scatterplots, PCA, K-means, and a few classifiers. PCA helped me see the groups, but the clusters didn't perfectly match the species. In the supervised species section I split the data before fitting the scaler and PCA, so the test rows stay separate.

## Run it

From this folder, use Python 3.11 or newer:

```bash
python -m pip install -r requirements.txt
jupyter lab
```

Open **Palmer Penguins Dataset Project.ipynb** and choose **Restart Kernel and Run All Cells**. The CSV is included under `data/`.

## My comparison on the official CSV

For the sex-label comparison, I dropped rows missing the measurements or label and used the same 80/20 split for each model (266 training and 67 test rows).

| Model | Test accuracy |
| --- | ---: |
| Most-common-label baseline | 46.3% |
| Logistic regression | 86.6% |
| Decision tree | 80.6% |
| Neural network | 86.6% |

Logistic regression tied the neural network on this split. I would start with logistic regression because it is simpler. The neural network hit its training iteration limit, and one split is not enough to say which model will do better on other data.

**About the rerun:** The original class file had nine columns. It wasn't in the repo and the exact export is unconfirmed. The table above is a new run on the official eight-column CSV, not a reproduction of the 87.5% logistic regression result saved in the class notebook.

## Data

The simplified [Palmer Penguins dataset](https://allisonhorst.github.io/palmerpenguins/) was prepared by Allison Horst, Alison Hill, and Kristen Gorman, based on measurements collected by Dr. Kristen Gorman and Palmer Station LTER. The data are made available under CC0. See [data/README.md](data/README.md) for the file source.
