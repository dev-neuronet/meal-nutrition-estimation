# AI-Powered Meal Nutrition Estimation

A deep learning project exploring how meal photographs
can be used to estimate calories, protein,
carbohydrates and fat.

Developed as part of my MS in Applied Data Science
& AI at the University of Denver.

## Explore the Project

- [Project Case Study](https://dev-neuronet.github.io/nutrition.html)
- [Try the Interactive Demo](https://dev-neuronet.github.io/nutrition-demo.html)
- [Jupyter Notebook](notebooks/meal_nutrition_estimation.ipynb)

## Project Objective

The objective was to understand how effectively
deep learning models can estimate nutritional
information from a single meal photograph.

I explored different neural network architectures
and compared their performance using the same
training, validation and test datasets.

## Dataset

The project uses the Nutrition5k dataset, developed
by Google Research.

A total of 3,262 meal images were used.

| Dataset | Images |
|---|---:|
| Training | 2,279 |
| Validation | 476 |
| Testing | 507 |

The four prediction targets are:

- Calories (kcal)
- Protein (g)
- Carbohydrates (g)
- Fat (g)

## Methodology

1. Data exploration and preparation
2. Image preprocessing and resizing
3. Target standardization
4. Baseline model development
5. CNN development and training
6. Transfer learning and fine-tuning
7. Model evaluation and selection
8. Error analysis

Models were selected using validation performance
before evaluation on the held-out test set.

## Model Performance

The following results are from the original
project experiment.

All values represent Mean Absolute Error (MAE).
Lower values indicate better performance.

| Model | Calories (kcal) | Protein (g) | Carbs (g) | Fat (g) |
|---|---:|---:|---:|---:|
| Mean Baseline | 168.41 | 15.09 | 13.73 | 10.65 |
| CNN 1 | 79.83 | 8.84 | 9.58 | 6.42 |
| CNN 2 | 79.19 | 9.18 | 9.93 | 6.48 |
| MobileNetV2 Frozen | 90.24 | 8.99 | 9.35 | 6.86 |
| MobileNetV2 Fine-tuned | 90.23 | 8.97 | 9.65 | 6.70 |
| EfficientNetB0 Frozen | 78.03 | 7.71 | 8.54 | 5.63 |
| **EfficientNetB0 Fine-tuned** | **70.06** | **7.09** | **8.07** | **5.27** |

Fine-tuned EfficientNetB0 was selected based on
validation performance.

## Interactive Demonstration

I also converted the trained model to ONNX
and integrated it into my portfolio website.

Visitors can upload a meal photograph and
receive estimated calories and macronutrients
directly in their browser.

[Try the Meal Nutrition Studio](https://dev-neuronet.github.io/nutrition-demo.html)

## Technologies Used

- Python
- TensorFlow and Keras
- NumPy
- Pandas
- Matplotlib
- Convolutional Neural Networks
- Google Colab
- ONNX

## What I Learned

- Preparing image datasets for regression problems.
- Building and evaluating convolutional neural networks.
- Comparing custom CNNs with pretrained models.
- Understanding the importance of validation datasets.
- Identifying model limitations through error analysis.
- Converting a trained model for browser-based inference.

## Running the Notebook

Open the notebook in Google Colab and select
a GPU runtime.

Follow the dataset download and preparation
steps before training the models.

The required Python libraries are listed
in requirements.txt.

The dataset and trained model files are not
included in this repository.

## Limitations

Estimating nutritional information from a photograph
is challenging because ingredient quantities,
portion sizes and hidden ingredients cannot always
be determined visually.

The model is intended as an academic experiment,
not a dietary or medical decision-making tool.

## Dataset Reference

[Nutrition5k Dataset](https://github.com/google-research-datasets/Nutrition5k)

Thames et al. (2021).
Nutrition5k: Towards Automatic Nutritional
Understanding of Generic Food. CVPR 2021.

## Author

Debasis Pani

MS Applied Data Science & AI
University of Denver

[Portfolio](https://dev-neuronet.github.io/)
