# DSA_PRACTISE-
# arrays.py

# Reverse an array
def reverse_array(arr):
    return arr[::-1]


# Find maximum element
def find_max(arr):
    return max(arr)


# Find second largest element
def second_largest(arr):
    arr = list(set(arr))  # remove duplicates
    arr.sort()
    return arr[-2]


if __name__ == "__main__":
    arr = [1, 5, 3, 9, 2]

    print("Original:", arr)
    print("Reversed:", reverse_array(arr))
    print("Max:", find_max(arr))
    print("Second Largest:", second_largest(arr))
    # recursion.py

# Factorial using recursion
def factorial(n):
    if n == 0 or n == 1:
        return 1
    return n * factorial(n - 1)


# Fibonacci using recursion
def fibonacci(n):
    if n <= 1:
        return n
    return fibonacci(n - 1) + fibonacci(n - 2)


if __name__ == "__main__":
    print("Factorial of 5:", factorial(5))
    print("Fibonacci of 6:", fibonacci(6))
