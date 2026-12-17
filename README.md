# CST1510_CW2 - COVID-19 Country Data Comparison

## Project Overview 

This application allows users to search, analyse and compare reported COVID-19 statistics across different countries.
The application was developed using python and streamlit.
The dataset is collected from an API, cleaned using pandas and stored in a local SQLite database.


## Features
- Registration and Login - Users can create an account and log in securely.
- Dashboard - Users can select countries and compare COVID-19 statistics using interactive charts.
- Manage - Users can add new records and update or delete records using their row IDs 
- Logout - Users can securely end their login session.
- Data - Users can search and sort COVID-19 records

## Data Source

The COVID-19 dataset was collected from the disease.sh API.

https://disease.sh/v3/covid-19/countries

The original dataset contains 231 records with five main columns.

- Country
- Cases
- Deaths
- Recovered
- Active


## Installation 

Ensure that python and Git are installed on your computer.

### 1. clone the repository

git clone https://github.com/hetanshhh/CST1510_CW2.git 


### 2. open project folder

cd CST1510_CW2 

### 3. create a virtual environment 

python -m venv .venv

### 4. Activate the virtual environment (Windows powershell)

`.\.venv\Scripts\Activate.ps1`


### 5. Install the required libraries 


python -m pip install -r requirements.txt 



## How to run the application 

### 1. Fetch the dataset (optional)


python fetch_data.py 

This command collects COVID-19 data from the API and saves the cleaned dataset into DATA/raw.csv.

This step is optional because the dataset is already included in the repository.


### 2. Load the dataset into the database

python load_data.py

This command creates the SQLite database and loads the CSV data into the records table.

Run this during the initial setup. Running it again will replace the existing records and remove any local record changes.


### 3. Launch the streamlit application 

python -m streamlit run main.py

The application will open in your default web browser 


### 4. Access the application 

Register a new account and log in using your credentials.
Once logged in, use the sidebar to navigate between the Data, Dashboard and Manage Pages.


## Project Structure

The project is divided into different files and folders,
each responsible for a specific task.

| File / Folder | Purpose |
|---|---|
| fetch_data.py | Collects and cleans COVID-19 data from the API. |
| load_data.py | Loads the CSV dataset into the SQLite database. |
| main.py | Handles the main application and login interface. |
| DATA/raw.csv | Stores the cleaned COVID-19 dataset. |
| DATA/app.db | Stores user accounts and COVID-19 records locally. |
| app_model/__init__.py | Identifies app_model as a Python package. |
| app_model/db.py | Establishes the database connection. |
| app_model/schema.py | Creates the users table. |
| app_model/users.py | Handles registration, login and password hashing. |
| app_model/records.py | Handles database CRUD operations. |
| app_model/session.py | Manages user login sessions and protects pages. |
| pages/1_data.py | Allows users to search and sort records. |
| pages/2_dashboard.py | Displays interactive charts and statistics. |
| pages/3_manage.py | Allows users to add, update and delete records. |
| requirements.txt | Contains the required Python libraries. |
| .gitignore | Helps prevent sensitive and unnecessary files from being committed. |
| README.md | Provides project information and installation instructions. |

## Testing Instructions 

The following manual tests can be performed to check whether the application is working correctly.

| Test No. | Test Description | Expected Results |
|---|---|---|
| 1 | Access the Data page without logging in. | A warning is displayed and access is restricted. |
| 2 | Register a new account using valid details. | The account is successfully created. |
| 3 | Log in using an incorrect password. | An error message is displayed. |
| 4 | Log in using the correct credentials. | The user can access all protected pages. |
| 5 | Select India and USA on the Dashboard. | Charts and statistics are updated for the selected countries. |
| 6 | Add a temporary record named testing with 50 cases. | The new record appears on the Data page. |
| 7 | Update the cases of the testing record from 50 to 60 using its row ID. | The updated value is displayed on the Data page. |
| 8 | Delete the testing record using its row ID. | The record is successfully removed from the database. |


## Acknowledgements

- The CST1510 university lab materials and Jupyter notebooks
  were used as the foundation for developing this application.

- The COVID-19 dataset was obtained from the disease.sh API.
  https://disease.sh/v3/covid-19/countries

- ChatGPT was used to help understand Python concepts,
  troubleshoot programming errors, resolve installation issues,
  understand GitHub commands.

## Author

Hetansh Patel

CST1510 - Coursework 2