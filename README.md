#include <iostream>

long long fib(int n)
{
    if (n <= 1)
        return n;
    return fib(n - 1) + fib(n - 2);
}

int main()
{
    int n;
    std::cout << "Введите n: " << std::endl;
    std::cin >> n;

    std::cout << "F(" << n << ") = " << fib(n) << std::endl;
    return 0;
}
