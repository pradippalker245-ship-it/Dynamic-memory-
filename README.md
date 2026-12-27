# Dynamic-memory-
My c++ language daily practice 
#include <iostream>
using namespace std;

int main()
{
    int *ptr;

    // Dynamic memory allocation
    ptr = new int;

    // Assign value
    *ptr = 100;

    cout << "Value = " << *ptr << endl;

    // Free allocated memory
    delete ptr;

    return 0;
}
