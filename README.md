# Running the Streamlit App Locally

To run the Streamlit app locally, follow these steps:

1. **Install Streamlit**: Ensure you have Streamlit installed in your Python environment. If not, you can install it using pip:
   ```bash
   pip install streamlit
   ```

2. **Clone the Repository**: Clone the repository to your local machine:
   ```bash
   git clone https://github.com/alishia-susan/ai-ml_exam.git
   cd ai-ml_exam
   ```

3. **Run the App**: Use the following command to run the Streamlit app:
   ```bash
   streamlit run app.py
   ```

4. **Open in Browser**: After running the app, it will automatically open in your default web browser. If not, you can visit `http://localhost:8501` in your browser.

# Deploying to Streamlit Cloud

To deploy the app to Streamlit Cloud, do the following:

1. **Sign Up / Login**: Go to [Streamlit Cloud](https://streamlit.io/cloud) and sign up or log in.

2. **New App**: Click on the 'New app' button.

3. **GitHub Repository**: Connect your GitHub account and select the repository you want to deploy, in this case, `ai-ml_exam`.

4. **Branch Selection**: Choose the branch you want to deploy (default is `main`).

5. **Deploy**: Click on the 'Deploy' button. It will take a few moments to deploy the app, and you'll see a link to your live app once it's done!

6. **Update**: Whenever you push changes to the GitHub repository, Streamlit Cloud will automatically update your app with the latest code.