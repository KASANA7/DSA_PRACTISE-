# strings.py

# Check palindrome
def is_palindrome(s):
    return s == s[::-1]


# Count vowels
def count_vowels(s):
    vowels = "aeiouAEIOU"
    count = 0

    for char in s:
        if char in vowels:
            count += 1

    return count


if __name__ == "__main__":
    text = "hello world"

    print("Is palindrome:", is_palindrome(text))
    print("Vowel count:", count_vowels(text))
