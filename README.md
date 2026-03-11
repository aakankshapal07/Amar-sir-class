# Amar-sir-class
1.Using for loop
#include <iostream>
using namespace std;

int main() {
    int n;
    cout << "Enter a number: ";
    cin >> n;

    for(int i = 1; i <= 10; i++) {
        cout << n << " x " << i << " = " << n * i << endl;
    }

    return 0;
}
2.Using while loop
#include <iostream>
using namespace std;

int main() {
    int n, i = 1;
    cout << "Enter a number: ";
    cin >> n;

    while(i <= 10) {
        cout << n << " x " << i << " = " << n * i << endl;
        i++;
    }

    return 0;
}
3.Using do while loop
#include <iostream>
using namespace std;

int main() {
    int n, i = 1;
    cout << "Enter a number: ";
    cin >> n;

    do {
        cout << n << " x " << i << " = " << n * i << endl;
        i++;
    } while(i <= 10);

    return 0;
}
