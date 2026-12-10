# Health Insurance Premium Predictor

**Presented by Jash**

This Streamlit interview demo estimates health insurance premiums from profile and plan details. Enter a profile and select **Predict** to see the estimate. The app uses separate regression models for ages 25 and under and ages 26 and over.

## Run locally

From the repository root, use Python 3.12 to install the dependencies and start the app.

```sh
python -m pip install -r requirements.txt
python -m streamlit run main.py
```

`prediction_helper.py` loads the saved models and scalers from `artifacts/`. The analysis and training notebooks are in `Notebook/`.

## Deploy as a separate demo

Publish this demo in its own GitHub repository. When creating an app in Streamlit Community Cloud, select the demo repository and branch, set the main file path to `main.py`, select Python 3.12, and choose a unique app URL. The repository root contains `requirements.txt` and the saved artifacts the app needs. [Streamlit deployment guide](https://docs.streamlit.io/deploy/streamlit-community-cloud/deploy-your-app/deploy)

## Project source

This interview demo adapts the original project's app and README presentation. [Original health insurance premium prediction repository](https://github.com/soham-2135/Health-insurance-premium-prediction-ml-project-regression) · [Apache 2.0 license](LICENSE)
