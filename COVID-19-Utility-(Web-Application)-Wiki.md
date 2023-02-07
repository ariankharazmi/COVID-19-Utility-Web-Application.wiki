# Welcome to the COVID-19-Utility-Web-Application Wiki!

## **What is it?**

**The COVID-19-Utility (Web Version)** is a program that gathers Coronavirus (COVID-19) data and employs its statistics onto an easy-to-understand Streamlit webpage. This is the first version, and is a work-in-progress, it will be further updated as more, major changes are made. This was made to further familiarize myself with the Python language and the Streamlit service. Being in an on-going pandemic, this tool will be useful to view COVID-19 data in an accessible manner for better understanding.

## **Development Cycle**
* 08-06-22 - 0.1 - Initialization: First version is created, using one data API and based on a weather data fetcher that was reworked for COVID-19 data. 
                   Did not work at all, very basic in nature.
* 08-25-22 - 1.0 - First version: The first major version of the program adding many new features such as Streamlit and a new way for user inputs to be matched to the API data and the program's dictionary for data fetching. 
* 08-26-22 - 1.1 - First (small) patch: Continue to work on 1.0, cleaning up the codebase and adding more Streamlit webpage text and links.
* 08-29-22 - 1.2 - Minor patch: Adding sidebar features, visualization features, and the date and time.
* 09-12-22 - 1.3 - Minor patch: Sorting stats, sidebar changes, and dict() improvements for statedata, countydata.
* 10-09-22 - 1.3.1 - Minor patch: Refactored and renamed State/County data, major errors fixed!
* 10-15-22 - 1.3.2 - Moderate update: Fixed circular errors, added Johns Hopkins API, added Quick Web Links.
* 10-18-22 - 1.3.3 - Minor patch: COVIDActNow data is fixed, dict() improvements, nulled out error-prone code.
* 10-19-22 - 1.3.4 - Minor fix: Matplotlib functionality added, codebase cleaned up
* 10-26-22 - 1.3.5 - Very small fix: Backend changes, limited Johns Hopkins University data functionality added.
* 10-29-22 - 1.3.6 - Moderate update: Added The New York Times as a new data source, added limited NYT functionality, foundations for National U.S COVID 
                     data added.
* 11-01-22 - 1.4 - Minor patch: More limited NYT COVID Data API functionality added, added countrydata.py
* 11-14-22 - Streamlit Launch - Initialization: Streamlit Web Application functionality launches! No terminal required. 
* 11-15-22 - 1.4.1 - Minor patch: NYT COVID Data functionality tweaked, added new dict() config, codebase changes.
* 11-16-22 - 1.4.2 - Moderate update: New dict() config changes, temporary NYT codestrings left in for testing, added FIPS codes for U.S States dict() 
                     config, updated Quick Web Links section to account for new *updated* Coronavirus Bivalent Vaccine.
* 12-09-22 - 1.4.3 - Minor patch: Cleaned up codebase, backend tweaks
* 12-31-22 - 1.4.4 - Small tweak (NYE Edition): Streamlit description tweaks and date/time functionality has been changed
* 02-02-23 - 1.4.5 - Small patch: Debugging, random number outputs in terminal fixed, dict/zip/str/list changes
* 02-06-23 - 1.5(C) - Major revamp: New API middleman for API --> location --> dict config used, much of old dict() config code removed, cleaned up 
                     codebase


## **Development Roadmap**
- Adding rest of NYT/JHU/COVIDActNow API terms and functionality for more COVID data
- Adding permissions for location access to be used for gathering COVID Data, as an alternative to selecting
- Updating selectbox to allow for state and county options to be used rather than typing in to console/terminal
- Making the webpage more visually interesting to look at
- Making the webpage into a hosted web application (via Streamlit Apps/GitHub pages)
- Adding email notification system
- Adding more COVID-19 Data statistics, such as ICU Bed Capacity and Community Levels (per CDC)
- COVID-19 Wave Predictive Model (To Be Determined)












