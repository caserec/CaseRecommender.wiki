Case Recommender contains routines for recommendation evaluation, including measures such as RMSE and MAE for the rating prediction task. For the item recommendation task, the available metrics are prec$@N$, recall$@N$, MAP$@N$ and NDCG$@N$. 

* Item Recommendation

`>> from caserec.evaluation.item_recommendation import ItemRecommendationEvaluation`

`>> ItemRecommendationEvaluation().evaluate_with_files(predictions_file, test_file)`

* Rating Prediction

`>> from caserec.evaluation.rating_prediction import RatingPredictionEvaluation`

`>> RatingPredictionEvaluation().evaluate_with_files(predictions_file, test_file)`

For both scenarios, internal $K$-fold cross-validation and Shuffle Sample is supported to validate the experiments. The framework also contains the All But One protocol and statistical tests, such as Wilcoxon signed-rank test and the two-sided paired t-test, in order to compare and evaluate the results. 
