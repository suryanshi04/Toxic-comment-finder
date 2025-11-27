ToxicSense 🛡️
A Deep Learning application that detects toxic content in text comments. Built with TensorFlow/Keras and Streamlit.

PythonTensorFlowStreamlit

📌 Project Overview
This tool analyzes text input and predicts the likelihood of it falling into 6 toxicity categories:

Toxic
Severe Toxic
Obscene
Threat
Insult
Identity Hate
It uses a Bidirectional LSTM (Long Short-Term Memory) neural network trained on the Jigsaw Toxic Comment Classification dataset.

⚙️ Installation & Setup
1. Clone the Repository
git clone https://github.com/suryanshi04/Toxic-comment-finder.git
cd comment-toxicity
3. Create Virtual Environment
It's recommended to use a virtual environment to manage dependencies.

# Windows
python -m venv venv
.\venv\Scripts\activate

# Mac/Linux
python3 -m venv venv
source venv/bin/activate
3. Install Dependencies
pip install -r requirements.txt
4. ⚠️ Important: Download Data
The training data is too large for GitHub. You must download it manually:

Go to the Kaggle Jigsaw Challenge.
Download train.csv.zip.
Extract it.
Create a folder named data in the project root.
Place train.csv inside data/.
Your folder structure should look like this:

comment-toxicity/
├── data/
│   └── train.csv
├── venv/
├── CommentToxicity.ipynb
└── app.py
🚀 Usage
Step 1: Train the Model
Before running the app, you need to train the neural network.

Open VS Code.
Open CommentToxicity.ipynb.
Select your kernel (venv).
Click Run All.
Wait for the process to finish. It will generate a file named toxicity.h5.
Step 2: Run the Web App
Once the model (toxicity.h5) is created, launch the Streamlit interface:

streamlit run app.py
The app will open in your browser at http://localhost:8501.

🛠️ Technologies Used
TensorFlow / Keras: Deep Learning model creation.
Pandas & NumPy: Data manipulation.
Gradio / Streamlit: Web user interface.
Matplotlib: Visualization.
🤝 Contributing
Feel free to fork this project and submit Pull Requests!
