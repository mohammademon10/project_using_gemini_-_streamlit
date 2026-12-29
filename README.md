# project_using_gemini_-_streamlit

An image-based note summarizer and quiz generator built with Streamlit and Gemini. Upload up to three note images to generate a Bangla summary, listen to it as audio, and create a quiz at your chosen difficulty.

## Run locally

1. Use Python 3.10 or newer.
2. Install the dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Set your Gemini API key as an environment variable named `GEMINI_API_KEY`. Do not commit the key to the repository.
4. Start the app:

   ```bash
   streamlit run app.py
   ```

## Deploy to Streamlit Community Cloud

1. Create a new app from this GitHub repository and select `app.py` as the main file.
2. In the app's **Settings > Secrets**, add:

   ```toml
   GEMINI_API_KEY = "your-gemini-api-key"
   ```

3. Deploy. Streamlit Cloud installs the packages listed in `requirements.txt`.

## Contributing

Bug reports and pull requests are welcome. Please keep API keys and other secrets out of commits, and include a brief description of any behavior changes.
