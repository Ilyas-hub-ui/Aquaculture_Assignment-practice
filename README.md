Comparison & Reflection

Both datasets — Kaggle’s Fish Market and the synthetic aquaculture one — were used to predict fish characteristics, but they clearly have different qualities.
In this project, I trained two classifiers (Logistic Regression and Random Forest) and two regressors (Linear Regression and Random Forest Regressor).

In almost every case, the Random Forest models performed better than the linear ones. They reached higher accuracy and R² scores because they can capture nonlinear relationships between variables like length, height, and feeding rate.
The linear models were still useful though — they were easier to understand and served as good baselines to see how much improvement more advanced models could bring.

The synthetic dataset gave smooth and consistent results since it was generated under controlled conditions, while a real dataset usually has more natural variation and imbalance. That variability is actually important, because it helps test how well models generalize in real-life situations.
When I looked at feature importance, measurements like body length and feed rate had the biggest impact on predicting weight, which makes sense biologically.

To sum up, Random Forests gave the best mix of accuracy and reliability, while linear models provided clarity and a quick way to benchmark performance. Together, they gave a complete picture of how machine learning can be used in aquaculture.

Responsible AI Discussion

Using AI in aquaculture can bring real benefits, but it also comes with responsibilities. Here are a few things I kept in mind while doing this project:

Bias and Representativeness
The synthetic data I used doesn’t fully reflect the diversity of real fish farms. Real conditions vary by species, water quality, and region, so the model might not perform equally well everywhere. In the future, it’s important to include data from different sources and environments.

Transparency and Explainability
Random Forest models work great but are harder to interpret. Tools like SHAP values or feature-importance charts can help explain why the model made certain predictions — something farmers would definitely want to know before trusting it.

Privacy and Data Use
If real farm data were used, it should be handled carefully — anonymized and securely stored. Farmers deserve to know how their data is collected and what it’s being used for.

Environmental Impact
AI can actually help make fish farming more sustainable — by predicting growth, optimizing feed, and reducing waste. Still, big models can be energy-intensive, so it’s good practice to use efficient methods and reuse existing models when possible.

Human Expertise Still Matters
AI tools should assist farmers, not replace them. Predictions should always be double-checked by people who understand the actual conditions on the farm.

Keeping Models Updated
Farming conditions and water parameters change over time. Regularly updating and retraining the models helps keep them accurate and relevant.

In short, using AI responsibly in aquaculture means building systems that are fair, transparent, sustainable, and supportive — helping both people and the environment in the long run.
