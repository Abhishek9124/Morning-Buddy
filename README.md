# Morning Intelligence Assistant 🌅

A personal morning companion application that helps you start your day with inspiration, weather updates, and personalized news.

## Features ✨

- **Daily Inspiration**: Start your day with beautiful morning images and inspiring quotes
- **Weather Updates**: Get real-time weather information for any city
- **Personalized News**: Fetch and read news based on your interests
- **News Summaries**: AI-powered summaries of news articles for quick reading

## Required API Keys �

Before running this project, you'll need to obtain the following API keys:

1. **OpenWeatherMap API Key**
   - Go to [OpenWeatherMap](https://openweathermap.org/api)
   - Sign up for a free account
   - Navigate to your API keys section
   - Copy your API key

2. **News API Key**
   - Visit [News API](https://newsapi.org/)
   - Create a free account
   - Get your API key from the dashboard
   - Free tier includes 100 requests per day

3. **Google Gemini API Key**
   - Go to [Google AI Studio](https://makersuite.google.com/app/apikey)
   - Sign in with your Google account
   - Create a new API key
   - Copy your API key

4. **SerpAPI Key**
   - Visit [SerpAPI](https://serpapi.com/)
   - Sign up for an account
   - Navigate to your dashboard
   - Copy your API key

## Prerequisites 📋

Before running this project, make sure you have:

1. Python 3.7 or higher installed
2. All required API keys (listed above)
3. Basic understanding of command line operations

## Installation 🚀

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/Morning-Buddy.git
   cd Morning-Buddy
   ```

2. **Create a virtual environment** (recommended)
   ```bash
   python -m venv venv
   ```

3. **Activate the virtual environment**
   - On Windows:
     ```bash
     .\venv\Scripts\activate
     ```
   - On macOS/Linux:
     ```bash
     source venv/bin/activate
     ```

4. **Install required packages**
   ```bash
   pip install -r requirements.txt
   ```

5. **Set up environment variables**
   1. Create a `.env` file in the project root
   2. Add all your API keys:
      ```
      GEMINI_API_KEY=your_gemini_api_key_here
      OPENWEATHER_API_KEY=your_openweather_api_key_here
      NEWS_API_KEY=your_news_api_key_here
      SERPAPI_KEY=your_serpapi_key_here
      ```

## Running the Application 🏃‍♂️

1. Make sure your virtual environment is activated
2. Run the Streamlit app:
   ```bash
   streamlit run app.py
   ```
3. The application will open in your default web browser

## How to Use 💡

1. **Home Page**
   - View inspiring quotes and beautiful morning images
   - Use the sidebar to navigate between features

2. **Weather Updates**
   - Enter any city name
   - Click "Fetch Information" to get current weather details

3. **News Section**
   - Enter your area of interest (e.g., Technology, Sports, Health)
   - Click "Fetch News" to get relevant articles
   - Read AI-generated summaries of each article
   - Click on article links to read the full story

## Troubleshooting 🔧

1. **API Key Issues**
   - Verify all API keys are correctly added to the `.env` file
   - Check if API keys are active and valid
   - Ensure you haven't exceeded API rate limits
   - For News API, check if you're within the daily request limit
   - Make sure all API keys are properly formatted in the `.env` file

2. If the application doesn't start:
   - Check if all requirements are installed
   - Verify Python version compatibility
   - Ensure Streamlit is installed correctly

## Dependencies 📦

- streamlit - For the web interface
- google-genai - For AI-powered news summarization
- requests - For API calls
- python-dotenv - For environment variable management

## Contributing 🤝

Feel free to fork this project and make improvements. Pull requests are welcome!

## License 📄

This project is open source and available under the MIT License.

---

Made with ❤️ using Python and Streamlit
