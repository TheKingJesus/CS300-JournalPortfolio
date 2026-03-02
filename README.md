# CS300-JournalPortfolio

Project One Run-Time and Memory Analysis

Overview

The purpose of the analysis is to determine the best data structure for an advising system based on the requirements of loading courses, searching for courses, and printing courses in alphanumeric order. The data structures considered are the vector, the hash table, and the binary search tree (BST).

Vector

Run-Time
Insert (append): O(1) amortized
Search: O(n)
Sort: O(n log n)
Print: O(n)

Memory
Contiguous storage
Low overhead
Possible allocation of extra space for resizing
Summary:
Vectors are simple and have low storage overhead. However, the search operation is not efficient unless the vector is sorted and binary search is used. The vector has to be sorted before the output can be done.

Hash Table

Run-Time
Insert: O(1) average, O(n) worst
Search: O(1) average, O(n) worst
Sorted print: O(n log n) (sort the table first)

Memory
Needs space for bucket table
Needs space for collision resolution
Higher overhead

Summary:
The hash table is efficient for searching. However, the output is not in any order.
working code that will sort and print out a list of the courses in the Computer Science program in alphanumeric order. 

Binary Search Tree (BST)

Run-Time
Insert: O(log n) average, O(n) worst case
Search: O(log n) average, O(n) worst case
In-order traversal: O(n)

Memory
Each node contains data and pointers
Higher than vector

Summary:
The BST data structure has an advantage when it comes to producing a sorted output, which is easily achieved with an in-order traversal. However, the run-time complexity is dependent upon the balance of the tree.

Comparison
Structure	Search	Insert	      Sorted Output	      Memory
Vector	    O(n)	    O(1) append    	          O(n log n)	          Low
Hash Table	    O(1) avg	     O(1) avg	          O(n log n)	          Medium–High
BST                  	O(log n) avg	    O(log n) avg	          O(n)	          Medium

Conclusion

In conclusion, for this project, a vector with a sorting criterion provides a very efficient and simple solution. The run-time complexity for a search operation is O(n), which, although linear, is acceptable considering that the dataset is relatively small and the memory overhead is minimal.


// *******************
// Pacifique Muganguzi
// 02-22-2026
// CS-300: PROJECT TWO
// *******************

#include <iostream>
#include <fstream>
#include <sstream>
#include <string>
#include <vector>
#include <algorithm>

using namespace std;

struct Course {
    string number;
    string title;
};

static vector<Course> loadCourses(const string& filename) {
    vector<Course> courses;
    ifstream file(filename);

    if (!file.is_open()) {
        cout << "Error: could not open " << filename << endl;
        return courses;
    }

    string line;
    while (getline(file, line)) {
        if (line.empty()) continue;

        stringstream ss(line);
        string number, title;

        getline(ss, number, ',');
        getline(ss, title, ',');

        if (!number.empty() && !title.empty()) {
            courses.push_back({number, title});
        }
    }

    return courses;
}

int main() {
    const string filename = "courses.txt";

    vector<Course> courses = loadCourses(filename);
    if (courses.empty()) {
        return 0;
    }

    sort(courses.begin(), courses.end(),
         [](const Course& a, const Course& b) {
             return a.number < b.number;
         });

    cout << "Here is a sample schedule:" << endl;
    for (const auto& c : courses) {
        cout << c.number << ", " << c.title << endl;
    }

    return 0;
}


Reflection
In these projects, I developed and implemented a system to efficiently store, retrieve, and display structured course data for the Computer Science advising program. The main challenge was not just to develop functionally correct code, but to identify the most appropriate data structures based on performance and memory constraints. By examining the characteristics of vectors, hash tables, and binary search trees, I compared the data structures to determine the most appropriate one. This is an essential skill that helped me implement the system, as I developed a C++ program that can efficiently handle course data and generate alphanumeric output.
During these projects, I improved my skill to approach problems analytically before coding. The main challenge involved issues of file parsing, input validation, and sorting. However, by breaking the problems into smaller modules and employing systematic debugging, I improved my programming skills. The experience helped me shift my perspective from just trying to get the code to work to designing the code with considerations for structure, scalability, and efficiency. The experience helped me understand that data structure is an essential aspect of building robust code.
