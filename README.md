# Advanced Data Structures — Assignment 1

A C++ command-line tool that encodes assignment text files into a binary submission format for the Advanced Data Structures course.

## How it works
- Accepts a source text file, an assignment ID, and one or more student IDs as command-line arguments
- Validates all inputs: file exists, assignment ID is 1–9, student IDs are in the valid range
- Reads the text file and converts each printable ASCII character to its 2-digit hex representation
- Writes the encoded output to a `.bin` file named `assign_{id}_{studentID1}_{studentID2}.bin`
- Rejects TAB characters and any non-printable characters with a descriptive error message

## Build & Run
```bash
g++ assign_encoder.cpp -o assign_encoder
./assign_encoder myassign.txt 1 2 20210001 20210002
```
