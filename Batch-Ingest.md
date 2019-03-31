# Preparing a Batch Ingest File
1. Create a spreadsheet with the correct [schema](#schema), and fill it with all the student information you would like to ingest.
1. Export the spreadsheet to a .tsv file.
1. Upload that .tsv file on the Batch Ingest page.

## Schema
The spreadsheet for your batch ingest should have the following headers:
* STUDENT_ID: This is a number assigned to each student by the university.
* LAST_NAME: The student's last name.
* FIRST_NAME: The student's first name.
* EMAIL: The student's email address.
* STATUS_IN_PROGRAM: This shows whether a student is active in their program.
* PROGRAM_CODE: This is the code that represents whatever program the student is in.
* PROGRAM_DESCRIPTION: This is a description to expand upon the program code.
* DEPARTMENT_NAME: Name of the department in which the student is enrolled. (Ex: Music, English, Physics)
* FACULTY_NAME: Name of the faculty in which the student is enrolled. (Ex: Arts, Science)
* CLASS_LEVEL: (Ex: 1st year, 2nd year)
* CATALOGUE_YEAR: The year in which the student started their program. (Ex: 2018-2019)
* PROGRAM_MAJOR_1: The student's primary major.


# Example TSV File


## Notes:
* The space between each word is a tab
* Each new row contains the information of 1 student
* The information may not line up exactly, tabs do not have to be of equal spacing
* An example of a TSV file can be found [here](https://en.wikipedia.org/wiki/Tab-separated_values)