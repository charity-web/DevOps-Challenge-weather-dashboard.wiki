
Day 1: Building a weather dashboard using AWS S3 and OpenWeather API

**Project Description**: A weather dashboard that integrates External API, cloud storage, and Python development to deliver real-time weather insights. This project demonstrates the following principles:

* External API Integration (OpenWeather API)    
* Cloud Storage (AWS S3)
* Infrastructure as Code
* Version Control (Git)
* Python Development
* Error Handling
* Environment Management

**Key Features:**
* The system uses Open weather API to fetch real-time weather data for multiple cities
* It extracts and displays weather details including temperature (°F), humidity, and weather conditions
* Automatically stores weather data in JSON format to an AWS S3 bucket for further analysis
* Supports multiple cities tracking
* Timestamps all data for historical tracking

**Prerequisites:**
* Language: Python 3.x
* Cloud Provider: AWS (S3)
* External API: OpenWeather API
* Git for version control
* Dependencies:
   * boto3 (AWS SDK)
   * python-dotenv
   * requests

**Directory Structure:**
```weather-dashboard/
├── src/                     # Source code directory
│   ├── __init__.py          # Makes src a Python package
│   └── weather_dashboard.py # Main application logic
├── tests/                   # Test cases (future implementation)
├── data/                    # Data storage (if needed locally)
├── .env                     # Environment variables file
├── .gitignore               # Git ignored files
├── requirements.txt         # Python dependencies
└── README.md                # Project documentation


**Setup Instructions**
1. Clone the repository:
git clone https://github.com/charity-web/DevOps-Challenge-weather-dashboard.git

3. Install dependencies:
pip install -r requirements.txt

4. Configure environment variables (.env):
OPENWEATHER_API_KEY=your_api_key
AWS_BUCKET_NAME=your_bucket_name

4.Configure AWS credentials:
aws configure

5. Run the application:
python src/weather_dashboard.py

Project Output:
![Output](https://github.com/user-attachments/assets/1fbbcd56-a02d-401f-8f36-873f17412efb)

Lessons learned:
How to securely store and manage API keys using environment variables.
Using Git for version control and tracking project changes.
Handling errors in distributed systems.

**Challenges faced**: I ran into an issue installing pip on WSL. I fixed it by updating the requests package from version 2.82.2 to 2.31



