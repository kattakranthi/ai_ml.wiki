Welcome to the ai_ml wiki!

<html>
<body>
<!--StartFragment--><h3><strong>What is AI (Artificial Intelligence)?</strong></h3><p><strong>Artificial Intelligence (AI)</strong> is a branch of computer science that enables machines to <strong>mimic human intelligence</strong>. AI systems can <strong>learn, reason, solve problems, understand language, and make decisions</strong>.</p><p>💡 <strong>Examples of AI:</strong></p><ul><li><strong>ChatGPT</strong> (understanding and generating human-like text)</li><li><strong>Self-driving cars</strong> (detecting objects and making driving decisions)</li><li><strong>Siri/Alexa/Google Assistant</strong> (speech recognition and response)</li><li><strong>Fraud detection</strong> (AI models flagging suspicious transactions)</li></ul><p>📌 <strong>Types of AI:</strong></p><ol><li><strong>Narrow AI (Weak AI)</strong> – Performs specific tasks (e.g., recommendation systems, chatbots).</li><li><strong>General AI (Strong AI)</strong> – Has human-like intelligence (not yet achieved).</li><li><strong>Super AI</strong> – Hypothetical AI that surpasses human intelligence.</li></ol><hr><h3><strong>What is ML (Machine Learning)?</strong></h3><p><strong>Machine Learning (ML)</strong> is a <strong>subset of AI</strong> that allows machines to <strong>learn from data</strong> without being explicitly programmed. Instead of following predefined rules, ML models identify patterns in data and make predictions.</p><p>💡 <strong>Examples of ML:</strong></p><ul><li><strong>Spam filters</strong> (Gmail detecting spam emails)</li><li><strong>Netflix recommendations</strong> (predicting what you’ll like based on past viewing)</li><li><strong>Credit risk assessment</strong> (banks predicting loan defaults)</li><li><strong>Face recognition</strong> (Facebook tagging friends in photos)</li></ul><p>📌 <strong>Types of ML:</strong></p><ol><li><strong>Supervised Learning</strong> – Trained on labeled data (e.g., predicting house prices).</li><li><strong>Unsupervised Learning</strong> – Finds patterns in unlabeled data (e.g., customer segmentation).</li><li><strong>Reinforcement Learning</strong> – Learns through trial and error (e.g., AI playing chess).</li></ol><hr><h3><strong>AI vs. ML: What’s the Difference?</strong></h3>
Feature | AI (Artificial Intelligence) | ML (Machine Learning)
-- | -- | --
Definition | The broader concept of machines simulating human intelligence | A subset of AI that learns from data
Purpose | Mimic human thinking, decision-making, and problem-solving | Find patterns in data and make predictions
Example | ChatGPT, Self-driving cars, Robotics | Spam filters, Netflix recommendations
Scope | Broad (includes ML, Deep Learning, NLP, etc.) | Narrow (one part of AI)

<p><strong>📌 Summary:</strong></p><ul><li><strong>AI</strong> = The <strong>big picture</strong> (machines acting smart).</li><li><strong>ML</strong> = A <strong>technique within AI</strong> (machines learning from data).</li></ul><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><h3><strong>1️⃣ Supervised Learning</strong></h3><p>🔹 <strong>Definition</strong>: In <strong>supervised learning</strong>, the model is trained on <strong>labeled data</strong>, meaning it learns from input-output pairs. The algorithm makes predictions and adjusts based on the correct answers.</p><p>💡 <strong>Examples:</strong></p><ul><li><strong>Email spam detection</strong> (Emails labeled as “spam” or “not spam”)</li><li><strong>House price prediction</strong> (Inputs: square feet, location → Output: price)</li><li><strong>Image recognition</strong> (Pictures labeled as “cat” or “dog”)</li></ul><p>📌 <strong>Types of Supervised Learning:</strong></p><ul><li><strong>Regression</strong> (Predicts continuous values, e.g., predicting house prices)</li><li><strong>Classification</strong> (Predicts categories, e.g., detecting spam emails)</li></ul><p>🔹 <strong>Example Code (House Price Prediction – Linear Regression)</strong></p><pre class="!overflow-visible"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary dark:bg-gray-950"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between rounded-t-md h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none">python</div><div class="sticky top-9 md:top-[5.75rem]"><div class="absolute bottom-0 right-2 flex h-9 items-center"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button></span><span class="" data-state="closed"><button class="flex select-none items-center gap-1"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre language-python"><span><span class="hljs-keyword">from</span> sklearn.linear_model <span class="hljs-keyword">import</span> LinearRegression
<span class="hljs-keyword">import</span> numpy <span class="hljs-keyword">as</span> np

<span class="hljs-comment"># Training data: [Square Feet] → [Price ($1000s)]</span>
X = np.array([<span class="hljs-number">500</span>, <span class="hljs-number">700</span>, <span class="hljs-number">800</span>, <span class="hljs-number">1000</span>, <span class="hljs-number">1200</span>, <span class="hljs-number">1500</span>]).reshape(-<span class="hljs-number">1</span>, <span class="hljs-number">1</span>)
y = np.array([<span class="hljs-number">150</span>, <span class="hljs-number">200</span>, <span class="hljs-number">220</span>, <span class="hljs-number">250</span>, <span class="hljs-number">300</span>, <span class="hljs-number">350</span>])

<span class="hljs-comment"># Train model</span>
model = LinearRegression()
model.fit(X, y)

<span class="hljs-comment"># Predict price for a 1100 sq ft house</span>
<span class="hljs-built_in">print</span>(<span class="hljs-string">"Predicted price:"</span>, model.predict([[<span class="hljs-number">1100</span>]])[<span class="hljs-number">0</span>])
</span></code></div></div></pre><hr><h3><strong>2️⃣ Unsupervised Learning</strong></h3><p>🔹 <strong>Definition</strong>: In <strong>unsupervised learning</strong>, the model is trained on <strong>unlabeled data</strong>, meaning it tries to find patterns and relationships without predefined answers.</p><p>💡 <strong>Examples:</strong></p><ul><li><strong>Customer segmentation</strong> (Grouping customers based on shopping behavior)</li><li><strong>Anomaly detection</strong> (Detecting fraudulent transactions)</li><li><strong>Topic modeling</strong> (Grouping similar news articles together)</li></ul><p>📌 <strong>Types of Unsupervised Learning:</strong></p><ul><li><strong>Clustering</strong> (Grouping similar data, e.g., K-Means clustering)</li><li><strong>Dimensionality Reduction</strong> (Simplifying data, e.g., PCA for image compression)</li></ul><p>🔹 <strong>Example Code (Customer Segmentation – K-Means Clustering)</strong></p><pre class="!overflow-visible"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary dark:bg-gray-950"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between rounded-t-md h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none">python</div><div class="sticky top-9 md:top-[5.75rem]"><div class="absolute bottom-0 right-2 flex h-9 items-center"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button></span><span class="" data-state="closed"><button class="flex select-none items-center gap-1"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre language-python"><span><span class="hljs-keyword">from</span> sklearn.cluster <span class="hljs-keyword">import</span> KMeans
<span class="hljs-keyword">import</span> numpy <span class="hljs-keyword">as</span> np

<span class="hljs-comment"># Customer data: [Annual Income ($1000), Spending Score (1-100)]</span>
X = np.array([[<span class="hljs-number">60</span>, <span class="hljs-number">50</span>], [<span class="hljs-number">80</span>, <span class="hljs-number">60</span>], [<span class="hljs-number">100</span>, <span class="hljs-number">70</span>], [<span class="hljs-number">40</span>, <span class="hljs-number">30</span>], [<span class="hljs-number">20</span>, <span class="hljs-number">10</span>]])

<span class="hljs-comment"># Train clustering model with 2 clusters</span>
model = KMeans(n_clusters=<span class="hljs-number">2</span>)
model.fit(X)

<span class="hljs-comment"># Predict cluster for a new customer</span>
<span class="hljs-built_in">print</span>(<span class="hljs-string">"Cluster:"</span>, model.predict([[<span class="hljs-number">90</span>, <span class="hljs-number">65</span>]])[<span class="hljs-number">0</span>])
</span></code></div></div></pre><hr><h3><strong>3️⃣ Reinforcement Learning (RL)</strong></h3><p>🔹 <strong>Definition</strong>: In <strong>reinforcement learning (RL)</strong>, an <strong>agent</strong> learns by interacting with an <strong>environment</strong> and receiving <strong>rewards or penalties</strong> based on its actions. The goal is to maximize rewards over time.</p><p>💡 <strong>Examples:</strong></p><ul><li><strong>Self-driving cars</strong> (Learning to drive by getting rewarded for safe driving)</li><li><strong>Game playing AI</strong> (AlphaGo, Chess AI)</li><li><strong>Robotics</strong> (Teaching a robot to walk)</li></ul><p>📌 <strong>Key RL Concepts:</strong></p><ul><li><strong>Agent</strong>: The learner (e.g., AI playing chess)</li><li><strong>Environment</strong>: The world the agent interacts with (e.g., chessboard)</li><li><strong>Actions</strong>: Choices the agent can make (e.g., move a chess piece)</li><li><strong>Reward</strong>: Feedback (positive or negative) for actions</li></ul><p>🔹 <strong>Example Code (Simple Q-Learning with OpenAI Gym – CartPole)</strong></p><pre class="!overflow-visible"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary dark:bg-gray-950"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between rounded-t-md h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none">python</div><div class="sticky top-9 md:top-[5.75rem]"><div class="absolute bottom-0 right-2 flex h-9 items-center"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button></span><span class="" data-state="closed"><button class="flex select-none items-center gap-1"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre language-python"><span><span class="hljs-keyword">import</span> gym

<span class="hljs-comment"># Create environment</span>
env = gym.make(<span class="hljs-string">"CartPole-v1"</span>)
state = env.reset()

<span class="hljs-keyword">for</span> _ <span class="hljs-keyword">in</span> <span class="hljs-built_in">range</span>(<span class="hljs-number">1000</span>):
    env.render()  <span class="hljs-comment"># Visualize the game</span>
    action = env.action_space.sample()  <span class="hljs-comment"># Random action</span>
    state, reward, done, _ = env.step(action)
    <span class="hljs-keyword">if</span> done:
        <span class="hljs-keyword">break</span>

env.close()
</span></code></div></div></pre><hr><h3><strong>Comparison Table</strong></h3>
Feature | Supervised Learning | Unsupervised Learning | Reinforcement Learning
-- | -- | -- | --
Uses Labeled Data? | ✅ Yes | ❌ No | ❌ No
Goal | Predict outcomes | Find patterns | Learn by trial & error
Example | Email spam detection | Customer segmentation | AI playing chess
Algorithms | Linear Regression, Decision Trees, Neural Networks | K-Means, PCA, Hierarchical Clustering | Q-Learning, Deep Q-Networks (DQN)

<div>
<strong><h3><p>ML Workflow Steps:</strong></h3><p>
<p>Data Collection: Gathering raw data from various sources like databases, APIs, or files.</p>
<p>Data Preprocessing: Cleaning and transforming data, including handling missing values, normalizing, and encoding categorical variables.</p>
<p>Feature Engineering: Creating new features from the existing data that might be more relevant for the model.</p>
<p>Model Selection: Choosing the right machine learning algorithm (e.g., linear regression, decision trees, neural networks) based on the problem.</p>
<p>Model Training: Training the model on the training dataset using the selected algorithm.</p>
<p>Model Evaluation: Evaluating the model's performance on a test dataset using metrics like accuracy, precision, recall, etc.</p>
<p>Hyperparameter Tuning: Fine-tuning the model's hyperparameters to improve performance (often using techniques like grid search or random search).</p>
<p>Model Deployment: Deploying the trained model into a production environment.</p>
<p>Monitoring and Maintenance: Continuously monitoring the model’s performance over time and retraining it when necessary to maintain accuracy.</p>
<div>


<h3><strong>1. Data Collection</h3></strong>
Python Libraries:

pandas: For handling datasets (CSV, Excel, SQL databases).
requests: For pulling data from APIs.
SQLAlchemy: For connecting and interacting with SQL databases.
Tools:

Apache Kafka: For real-time data collection.
Apache Nifi: For managing and automating data flows.

<h3><strong>2. Data Preprocessing</h3></strong>
Python Libraries:

pandas: For data manipulation (cleaning, transformations).
scikit-learn: For scaling, encoding, and preprocessing data.
numpy: For numerical operations.
missingno: For visualizing missing data.
Tools:

TensorFlow Data (TF.data): For handling large datasets efficiently.

<h3><strong>3. Feature Engineering</h3></strong>
Python Libraries:

pandas: For feature creation.
feature-engine: For easy feature engineering techniques.
scikit-learn: For dimensionality reduction (e.g., PCA).
Tools:

DataRobot: For automated feature engineering.
Featuretools: For automated feature engineering.

<h3><strong>4. Model Selection</h3></strong>
Python Libraries:

scikit-learn: For traditional ML algorithms (linear regression, decision trees, etc.).
xgboost, lightgbm: For gradient boosting models.
tensorflow, pytorch: For deep learning models.
Tools:

AutoML Tools (e.g., H2O.ai, Google AutoML): For automated model selection.

<h3><strong>5. Model Training</h3></strong>
Python Libraries:

scikit-learn: For training models (classification, regression).
tensorflow, keras: For deep learning.
xgboost, lightgbm: For gradient boosting models.
Tools:

Kubeflow: For end-to-end ML workflows, including training.
MLflow: For tracking experiments, models, and versions.

<h3><strong>6. Model Evaluation</h3></strong>
Python Libraries:

scikit-learn: For evaluating models with metrics like accuracy, precision, recall, etc.
matplotlib, seaborn: For visualizing model performance (ROC curves, confusion matrices).
Tools:

MLflow: For model tracking and evaluation.
Weights & Biases: For tracking experiments and visualizing performance.

<h3><strong>7. Hyperparameter Tuning</h3></strong>
Python Libraries:

scikit-learn: For GridSearchCV or RandomizedSearchCV.
optuna: For hyperparameter optimization.
hyperopt: For optimization via Bayesian methods.
Tools:

Optuna: For advanced hyperparameter tuning.
Ray Tune: For distributed hyperparameter tuning.

<h3><strong>8. Model Deployment</h3></strong>
Python Libraries:

Flask or FastAPI: For building lightweight REST APIs to serve models.
TensorFlow Serving: For serving TensorFlow models.
TorchServe: For serving PyTorch models.
ONNX Runtime: For deploying models across different platforms.
Tools:

AWS SageMaker: For model deployment, training, and management.
Google AI Platform: For model deployment on Google Cloud.
KubeFlow: For deploying models in Kubernetes environments.
MLflow: For model management and deployment (supports multiple environments).

<h3><strong>9. Monitoring & Maintenance</h3></strong>
Python Libraries:

prometheus_client: For monitoring model performance metrics in real-time.
mlflow: For logging and tracking model performance.
TensorBoard: For visualizing performance metrics of deep learning models.
Tools:

Evidently AI: For continuous monitoring of ML models, detecting concept drift and model degradation.
Prometheus & Grafana: For collecting and visualizing monitoring metrics (e.g., latency, throughput, etc.).
Seldon: For model monitoring and management in production.
DataRobot: For model drift detection and monitoring.

<html>
<body>
<!--StartFragment--><h2 data-start="3275" data-end="3305"><strong data-start="3278" data-end="3305">Related ML Libraries</strong></h2><p data-start="3306" data-end="3352">Here are some additional ML-related libraries:</p>
<table>
<tr>
<td>Library </td> <td> Purpose </td>
</tr>
<tr><td>TensorFlow  </td> <td> Deep Learning framework by Google, alternative to PyTorch.</td>
<tr><td>XGBoost  </td> <td> Gradient boosting for high-performance ML models.</td>
<tr><td>LightGBM  </td> <td> Fast and efficient gradient boosting, especially for tabular data.</td>
<tr><td>Keras  </td> <td> High-level API for TensorFlow (simplifies deep learning).</td>
<tr><td>ONNX Runtime  </td> <td> Fast inference engine for ONNX models.</td>
<tr><td>Hugging Face Transformers  </td> <td> Pre-trained models for NLP, Vision, and Speech AI.</td>
</table>
<!--EndFragment-->
</body>
</html>
