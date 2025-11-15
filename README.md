#include <iostream>
using namespace std;

int main() {
    int value = 42;
    int* p = &value;

    cout << *p << endl;

    int* arr;
    arr[0] = 10;

    char c = 'A';
    int* q = &c;

    cout << *q << endl;
    return 0;
}
