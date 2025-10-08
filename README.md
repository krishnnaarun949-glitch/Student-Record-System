input:

#include <iostream>
#include <vector>
#include <iomanip>

using namespace std;

// Structure to hold student information
struct Student {
    string name;
    float grade;
    int attendance;
};

// Function declarations
void addStudent(vector<Student>& students);
void displayStudents(const vector<Student>& students);
void updateStudent(vector<Student>& students);
void searchStudent(const vector<Student>& students);

int main() {
    vector<Student> students;
    int choice;

    do {
        cout << "\n===== Student Record Management System =====\n";
        cout << "1. Add Student\n";
        cout << "2. View All Students\n";
        cout << "3. Update Student Record\n";
        cout << "4. Search Student by Name\n";
        cout << "5. Exit\n";
        cout << "Enter your choice (1-5): ";
        cin >> choice;
        cin.ignore();  // Ignore newline after choice input

        switch (choice) {
            case 1:
                addStudent(students);
                break;
            case 2:
                displayStudents(students);
                break;
            case 3:
                updateStudent(students);
                break;
            case 4:
                searchStudent(students);
                break;
            case 5:
                cout << "Exiting program. Goodbye!\n";
                break;
            default:
                cout << "Invalid choice! Please enter a number between 1 and 5.\n";
        }
    } while (choice != 5);

    return 0;
}

// Add a new student
void addStudent(vector<Student>& students) {
    Student s;
    cout << "Enter student name: ";
    getline(cin, s.name);
    cout << "Enter grade (0.0 - 100.0): ";
    cin >> s.grade;
    cout << "Enter attendance (days present): ";
    cin >> s.attendance;
    cin.ignore();

    students.push_back(s);
    cout << "Student added successfully!\n";
}

// Display all students
void displayStudents(const vector<Student>& students) {
    if (students.empty()) {
        cout << "No student records found.\n";
        return;
    }

    cout << left << setw(20) << "Name"
         << setw(10) << "Grade"
         << setw(10) << "Attendance" << "\n";
    cout << string(40, '-') << "\n";

    for (const auto& s : students) {
        cout << left << setw(20) << s.name
             << setw(10) << s.grade
             << setw(10) << s.attendance << "\n";
    }
}

// Update student record
void updateStudent(vector<Student>& students) {
    string name;
    cout << "Enter student name to update: ";
    getline(cin, name);

    bool found = false;
    for (auto& s : students) {
        if (s.name == name) {
            cout << "Enter new grade: ";
            cin >> s.grade;
            cout << "Enter new attendance: ";
            cin >> s.attendance;
            cin.ignore();
            cout << "Record updated successfully.\n";
            found = true;
            break;
        }
    }

    if (!found) {
        cout << "Student not found.\n";
    }
}

// Search for a student
void searchStudent(const vector<Student>& students) {
    string name;
    cout << "Enter student name to search: ";
    getline(cin, name);

    bool found = false;
    for (const auto& s : students) {
        if (s.name == name) {
            cout << "\nStudent found:\n";
            cout << "Name: " << s.name << "\n";
            cout << "Grade: " << s.grade << "\n";
            cout << "Attendance: " << s.attendance << "\n";
            found = true;
            break;
        }
    }

    if (!found) {
        cout << "Student not found.\n";
    }
}

output:

===== Student Record Management System =====
1. Add Student
2. View All Students
3. Update Student Record
4. Search Student by Name
5. Exit
Enter your choice (1-5): 
