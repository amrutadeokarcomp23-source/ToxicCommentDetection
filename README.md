🛡️ Toxic Comment Detection System
A web-based application that detects toxic comments in real-time using Natural Language Processing (NLP) and deep learning. It prevents users from submitting toxic remarks by displaying a warning pop-up and blocking the message. When a user submits a non-toxic comment, a pop-up appears saying "Comment submitted successfully," and the comment is displayed under the respective post. If the comment is toxic, a pop-up appears saying "You cannot enter a toxic comment."

🔍 Features
🔐 User login interface
💬 Comment input section
⚠️ Real-time toxicity detection with a popup warning
✅ Only non-toxic comments are submitted and displayed
🤖 LSTM model trained on labelled comment data
🛠️ Tech Stack
Frontend: HTML, CSS, JavaScript
Backend: Python (Flask API)
Machine Learning: TensorFlow/Keras, LSTM, Word Embeddings
Dataset: Toxic Comment Classification Challenge - Kaggle
🖼️ Screenshots
🔐 Login Page
Login Page

🖥️ User Dashboard / Page 1
Page 1

💬 Comment Box View
Page 2

❌ Toxic Comment Blocked
Page 3

✅ Non-Toxic Comment Submitted
Page 4

📄 Non-toxic pop-up
Page 5

📦 Installation
Clone the repository:
git clone https://github.com/amrutadeokar/CommentToxicity.git
cd commenttoxicity
Set up the Python environment:
pip install -r requirements.txt
Start the backend server:
python model_server.py
Open frontend/myweb.html in a browser to interact with the frontend.
🚀 Usage
Log in with any credentials.
Type a comment in the textbox. - If the comment is non-toxic, it will be posted below. - If the comment is toxic, a warning pop-up will appear, and the comment will be blocked.
📚 Learnings
Applied deep learning for toxic text classification
Trained and deployed an LSTM model using real-world data
Integrated an ML model with a frontend interface
Learned full-stack development and API communication
