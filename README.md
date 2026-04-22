# 📊 Macro-Financial-Data

This project automates the collection, processing, and storage of
macro-financial data from multiple global economic sources. It compiles
datasets, exports them into structured files, and uploads them to Google
Drive for easy access and sharing.

## 🚀 Features

-   📥 Automated data extraction from:
    -   BIS Liquidity indicators
    -   IMF GDP data
    -   Economic Policy Uncertainty (EPU) index
    -   VIX historical data
-   🧹 Data processing and transformation into Excel format
-   📦 Automatic zipping of downloaded datasets
-   ☁️ Google Drive integration using a service account:
    -   Upload files
    -   Delete existing files
    -   List stored files
-   🗂️ Directory management (auto-clearing old files)
-   🕒 Logging of last execution timestamp

------------------------------------------------------------------------

## 📁 Project Structure

    Macro-Financial-Data/
    │
    ├── data.py                # Main script (entry point)
    ├── download zip/          # Folder containing all downloaded datasets
    ├── last download/         # Stores CSV file with last execution timestamp
    ├── download.zip           # Zipped output of processed data
    ├── .env                   # Environment variables (API keys, credentials)
    ├── .gitignore             # Git ignore rules
    └── README.md              # Project documentation

------------------------------------------------------------------------

## ⚙️ Setup Instructions

### 1. Clone the repository

    git clone https://github.com/your-username/Macro-Financial-Data.git
    cd Macro-Financial-Data

### 2. Install dependencies

    pip install google-api-python-client google-auth pandas requests pandasql python-dotenv

### 3. Configure environment variables

Create a `.env` file and include:

    GOOGLE_DRIVE_FOLDER_ID=your_folder_id
    SERVICE_ACCOUNT_FILE=path_to_service_account.json

------------------------------------------------------------------------

## ▶️ Usage

Run the main script:

    python data.py

This will: 1. Download macro-financial datasets
2. Process and save them into Excel files
3. Compress outputs into a ZIP file
4. Upload results to Google Drive
5. Log the execution timestamp

------------------------------------------------------------------------

## 🔐 Google Drive Integration

This project uses a **Google Service Account** for authentication.

Steps: 1. Create a service account in Google Cloud Console
2. Download the JSON key file
3. Share your target Google Drive folder with the service account email
4. Add the file path in `.env`

------------------------------------------------------------------------

## 📌 Notes

-   Ensure your `.env` file is not committed (already covered in
    `.gitignore`)
-   The script automatically clears old files before generating new
    outputs
-   Execution logs are stored in the `last download folder`

------------------------------------------------------------------------

## 📈 Use Case

This tool is useful for: - Economists and researchers
- Macro-financial monitoring
- Automated data pipelines
- Central banking or policy analysis workflows

------------------------------------------------------------------------

## 🛠️ Future Improvements

-   Add scheduling (cron/airflow)
-   Expand data sources
-   Add dashboard or visualization layer
-   Improve error handling and logging
