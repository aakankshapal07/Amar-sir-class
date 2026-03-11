# Amar-sir-class
1.Using if-else
#include <iostream>
using namespace std;

int main() {
    int n;
    cout << "Enter a number: ";
    cin >> n;

    if(n % 2 == 0) {
        cout << "Number is Even";
    }
    else {
        cout << "Number is Odd";
    }

    return 0;
}
2.Using Case/switch
#include <iostream>
using namespace std;

int main() {
    int day;
    cout << "Enter number (1-7): ";
    cin >> day;

    switch(day) {
        case 1: cout << "Monday"; break;
        case 2: cout << "Tuesday"; break;
        case 3: cout << "Wednesday"; break;
        case 4: cout << "Thursday"; break;
        case 5: cout << "Friday"; break;
        case 6: cout << "Saturday"; break;
        case 7: cout << "Sunday"; break;
        default: cout << "Invalid input";
    }

    return 0;
}
3.Using nested if
#include <iostream>
using namespace std;

int main() {
    int a, b, c;

    cout << "Enter three numbers: ";
    cin >> a >> b >> c;

    if (a > b) {
        if (a > c) {
            cout << "A is the largest number";
        } 
        else {
            cout << "C is the largest number";
        }
    } 
    else {
        if (b > c) {
            cout << "B is the largest number";
        } 
        else {
            cout << "C is the largest number";
        }
    }

    return 0;
}
4.If-else-if-ladder
#include <iostream>
using namespace std;

int main() {
    int marks;

    cout << "Enter marks: ";
    cin >> marks;

    if(marks >= 90) {
        cout << "Grade A";
    }
    else if(marks >= 75) {
        cout << "Grade B";
    }
    else if(marks >= 60) {
        cout << "Grade C";
    }
    else if(marks >= 40) {
        cout << "Grade D";
    }
    else {
        cout << "Fail";
    }

    return 0;
}
