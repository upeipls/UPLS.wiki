# Schema
## UPLS table
This is the main table for storing student information. The basic headers are as follows:  

**A)** STUDENT_ID: This is a number assigned to each student by the university.  

**B)** LAST_NAME: The student's last name.  

**C)** FIRST_NAME: The student's first name.  

**D)** EMAIL: The student's email address.  

**E)** STATUS_IN_PROGRAM: This shows whether a student is active in their program.  

**F)** PROGRAM_CODE: This is the code that represents whatever program the student is in.  

**G)** PROGRAM_DESCRIPTION: This is a description to expand upon the program code.  

**H)** DEPARTMENT_NAME: Name of the department in which the student is enrolled. (Ex: Music, English, Physics)  

**I)** FACULTY_NAME: Name of the faculty in which the student is enrolled. (Ex: Arts, Science)  

**J)** CLASS_LEVEL: (Ex: 1st year, 2nd year)  

**K)** CATALOGUE_YEAR: The year in which the student started their program. (Ex: 2018-2019)  

**L)** PROGRAM_MAJOR_1: The student's primary major.  

**M)** LIBRARIAN: The librarian assigned to this student.  

**N)** FROZEN_UPLS_ACCOUNT: Boolean value that represents whether the student has opted out of the personal librarian program.  

**O)** GENERAL_COMMENT: A space for librarians to make notes on each of their students to help prepare for meetings and such.  

**P)** DATE_ADDED_TO_SYSTEM: The date on which the student was added to this database.  


More headers may be added by the system over time to add 'categories' containing simple boolean values. (Ex: HONOURS_THESIS, POETRY, MODERNISM, ERGONOMICS)

## INTERACTION_TRACKING table
This is a simple table for storing information on each librarian's interactions with their students.

**A)** STUDENT_ID: This is a number assigned to each student by the university.

**B)** INTERACTION_TYPE: This is the type of interaction. All values in this column must come from the list of interaction types in the INTERACTIONS_LIST column of the INTERACTIONS table. (Ex: Email, Phone, Meeting)

**C)** INTERACTION_NOTE: This is a space for the librarian to make notes on the interaction for their own use in preparing for future interactions with the given student.

**D)** INTERACTION_DATE: The date the interaction occurred.

**E)** LIBRARIAN_INITIATED: Yes, if the librarian initiated the interaction. No, if the student initiated the interaction.

**F)** FOLLOW_UP: Yes, if the interaction was a follow-up on a previous interaction. Otherwise, no.

**G)** MINUTES: The length of the interaction in minutes.

**H)** COMMUNICATION_CHANNEL: ?

**I)** URL: Relevant links, such as resources recommended by the librarian in the interaction.

## PROGRAMS_AND_LIBRARIANS table
This is essentially a lookup table to programmatically assign librarians to students based on the students' program.

**A)** PROGRAM: The program at the university. (Ex: 'BA, Major in Economics')

**B)** LIBRARIAN: The librarian assigned to oversee students in the given program.

## LIBRARIANS table
This table is just to store a list of currently employed librarians.

**A)** LIBRARIAN_LIST: Each cell in this column just contains the name of a librarian.

## INTERACTIONS table
This table is just to store a list of interaction types to be used in the [INTERACTION_TRACKING table](#INTERACTION_TRACKING-table).

**A)** INTERACTIONS_LIST: Each cell in this column just contains the name of a type of interaction. (Ex: Email, Phone, Meeting)

## HEADER_VOCAB_TYPE
This table is used to store the type and vocabulary of every column in UPLS table, including columns that can later be added by users. The first row is the header that is equal to the UPLS header. The second row contains types. If there are values below the second row, that means that head is limited to that listed vocabulary.