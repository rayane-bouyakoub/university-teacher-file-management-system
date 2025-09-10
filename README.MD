# university-teacher-file-management-system

This project implements a binary file named **`ENSEIGNANT-MESRS.bin`** containing information about teachers across all Algerian universities.  
The file is organized according to the **LObarreF method** (List, Unordered, Fixed-size records), where each block can contain up to 1024 records.

## 📌 Record Structure
Each record is composed of the following 12 fields:  
`RegistrationNumber, LastName, FirstName, BirthDate, BirthWilaya, Gender, BloodGroup, RecruitmentDate, Grade, Speciality, LastDiploma, UniversityInstitution`.

## 📌 Project Requirements
The system includes the following functionalities:
1. **Initial creation of the binary file** with N records generated randomly:
   - RegistrationNumber (6-digit ID), names with random characters, valid birth dates, wilayas, gender, blood group, recruitment dates, grades, specialities, diplomas, and university institutions.
2. **File cleaning module** to remove duplicates created during random generation.
3. **Record management operations**:
   - Add a new teacher.
   - Modify the university institution of a teacher (mutation).
   - Delete a record by `RegistrationNumber`.
   - Delete all records of a given speciality.
4. **Query modules**:
   - Retrieve teachers working in a given institution with seniority between two values.
   - Retrieve teachers working in a given region (West, Center, East).
5. **File operations**:
   - Encode and decode the binary file.
   - Display the file header, number of read/write operations (`LireDir` and `EcrireDir`), and graphical representation of the global and internal organization of the first three blocks.
6. **Indexing support**:  
   Index tables and backup files are used to accelerate queries and data management.

## 📖 Notes
- The project is fully implemented in C.  
- The system is designed as a menu-driven application for executing all modules.