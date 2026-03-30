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
