# What are the challenges we faced setting it up?
To summarise, most of the time we spent debugging was due to differences in the training environment and the serving environment, specifically python environments and packages. Most of the rest of the issues were due to us trying to figure out how to set up the system and how best to create a "realistic" workflow from the project.
## General issues
* The different python environment specifications files in the projects and the additional requirements needed for other parts of the project mean it's quite difficult to understand the correct python .  
There is a `conda.yaml` environment that _can_ be used for training (we use a docker image)  
Then there is a `requirements.txt` file that is bundled with the model (but not used by pytorch by default).  
There is an environment used by the serve server which needs mlflow-torchserve.  
Each of these may get built slightly differently and mean you could have issues deploying a trained model, or even worse silent bug
* We ran into a **lot** of issues getting the training and serving environments to work together, mostly due to what seemed like deserialisation issues with pickle when deploying. This is already discussed above, but it even reared its head with two different python versions (3.7 vs 3.8)  
There is a solution coming in a later release ([already merged to master in `mlflow`](https://github.com/mlflow/mlflow/pull/3705)) which will allow saving of state_dict version of the pytorch model. Since the state_dict isn't pickled, it's a much more future-proof setup and is recommended by pytorch as the way to save the model.
## Serve specific
* In general getting the `serve` python environment created properly isn’t straightforward. Need to first run `install_dependencies.py` from the `serve` repo, then install model specific packages from the `requirements.txt` file which isn’t immediately obvious from docs.
* It is quite easy to make the `torchserve --start` model_store directory be silently different from the `mlflow deployments create` model_store directory, and the error that you get when this happens is very generic.   
(solution is to pass `-C "EXPORT_PATH=path/to/torchserve/model_store"` when running `mlflow deployments create`) 
* The python model and handler files could easily get out of sync with what’s in the model registry. A potential solution is to upload those files as extra_files but we didn't test this. There is a commit sha, but other than dockerising, this could cause bugs as projects develop.
## Training specific
* Lighting modules allows much richer mlflow autologging than standard pytorch, but doesn’t allow adding extra_files  to the saved model (e.g. a vocabulary file) which meant we couldn't use it.  
This is an [active issue](https://github.com/mlflow/mlflow-torchserve/pull/42) on mlflow so may get solved
* Logging large models (like a bert model!) can time out easily when uploading to bucket storage, a timeout flag needs to be added to log_models to allow for this (more than the `await_registration` flag) 
* bert example we used only used `save_model` to save the model locally, could be made more general by using `log_model` (requires the user to set up a sql backed tracking server)
## MLflow specific
* Model stages (e.g. `Production`) seem interesting at the beginning, but don’t fit well into a dockerised pipeline (as far as we see it).  
We chose to ignore the staging and simply create an image from each trained model, choosing which one to release through release commits.  
What is nice about this is that it puts more opportunity for review and auditing of go-to-production events. MLflow would allow a model to go to production with a simple click on the UI, which leaves a lot of room for user error.  
In addition, using something like releases allows for opportunity for automation, though it seems MLflow will be adding webhooks to allow automation here.
* Although mlflow logs latest code commit sha, there can be arbitrary changes made on top of this. This caused confusion when results from two users didn't line up even though the commit sha was the same.
# What are the nice things we liked about the setup?
* It's simple and straightforward to run MLflow within its default set up. This helps a lot during Experimentation when you are trying to decide the best model to your project, tune hyperparameters or proof a concept. One can easily trace back to which data or code led to a model as well. That's pretty awesome when you think that you would need to coordinate between multiple tools and files to normally achieve that.
* The two BertNewsClassification projects in the mlflow and mlflow-torchserve  repos are really well put together, we were all able to get a working version of both projects working in a very short time. They allowed 4 people who had no mlflow experience and very little pytorch experience to get up to speed with both technologies.
* I was really impressed with the logging that is done from Lightning training. The detailed metrics and parameters being tracked would be super useful (and are way more comprehensive than I'd ever do on my own)
* Though we outline some rough edges that are still in this very new integration, it is still quite a seamless process to deploy a model ready for serving such a complex model. We didn't even look at the torchscript part, which would allow this to scale to a huge level of performance.