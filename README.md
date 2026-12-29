## Random forest 
This project contains an implementation of the Random Forest algorithm and also some testing done with it.

#### How to build
run `uv run setup.py build_ext --inplace` then `uv run main.py` or just run the `full_run.sh` script

#### Features
- Built with cython and with multithreading (disable GIL for large speedups)

#### Some comparisons to sklearn
- The training time is comparable to the sklearn implementation (≈ 1.1-1.2 the time it takes for sklearn to converge)
- Test data metrics such as accuracy approximately the same as the sklearn implementation
- Training data metrics slightly better than testing data metrics but not as good as the sklearn implementation

#### Tested on 
https://archive.ics.uci.edu/dataset/183/communities+and+crime

#### Results found
<img width="666" height="381" alt="image" src="https://github.com/user-attachments/assets/a11757cf-1ad0-474b-b0eb-39ceafbc847c" />

accuracy: `no_of_correct_pred / total_no_of_pred`

precision: `true_positives / (true_positives + false_positives)`

recall: `true_positives / (true_positives + false_negatives)`

specificity: `true_negatives / (true_negatives + false_positives)`

fscore: `2 / ((1 / (precision / division)) + (1 / (recall / division)))`

For more details see `random_forest.pdf`

#### The process
The implementation of this model was part of a two man project. My collegue implemented an NLP solution while I implemented the random forest solution.
The process of analyzing a the classification problem we use ML on is documented in the `progess` directory
