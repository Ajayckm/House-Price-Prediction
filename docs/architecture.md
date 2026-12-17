
# System Architecture

The project follows a machine learning workflow consisting of data acquisition, preprocessing, model development, evaluation and application deployment.

## Workflow

1. Download Ames Housing dataset from Kaggle.
2. Validate and clean the dataset.
3. Perform exploratory data analysis.
4. Engineer property-related features.
5. Train and compare regression models.
6. Select the ensemble using cross-validation.
7. Calibrate prediction intervals.
8. Evaluate using random and temporal holdout datasets.
9. Save model artefacts and evaluation outputs.
10. Deploy the prediction interface using Gradio.

## Application

The Gradio interface supports:
- Individual property price estimation.
- Batch CSV prediction.
- Model evaluation.
- Historical market insights.
- Project artefact export.

The demonstration runs through Google Colab and is not a permanently hosted production service.
  
