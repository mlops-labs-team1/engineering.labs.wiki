Welcome to the engineering.labs wiki!
# Team Members
The 4 cowboy coders:
- [Alexey Naiden](https://www.linkedin.com/in/alexeynaiden/)
- [John Savage](https://www.linkedin.com/in/johnsavageireland/)
- [Michel Vasconcelos](https://www.linkedin.com/in/michel-vasconcelos-8273008/)
- [Varuna Jayasiri](https://www.linkedin.com/in/vpjayasiri/)

# MLflow
While we can afford to keep it up, you can visit our MLflow tracking server [here](http://35.185.111.8:5000).

You could even run MLflow projects [like](https://github.com/mlflow/mlflow-torchserve/tree/master/examples) [these](https://github.com/mlflow/mlflow/tree/master/examples) and use it as your tracking server by setting
`export MLFLOW_TRACKING_URI=http://35.185.111.8:5000` before running. You just won't be able to log model artifacts as you won't have the required Google Cloud Storage access.

# Web App
Visit our web app [here](https://engineeringlab.uc.r.appspot.com/) to enter some news articles and see our predictions.

The app is running on Google App Engine.

# Torchserve
If you want to interact with our torchserve instance which the web app is predicting from, run
```bash
curl https://news-bert-service-52ehdii2ta-rj.a.run.app/predictions/news_classification -A "This year business is good" 
```
The torchserve container is running on Google Cloud Run.
