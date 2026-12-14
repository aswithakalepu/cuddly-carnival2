# cuddly-carnival2
/*Project title: Password Strength Checker Domain: Cybersecurity Programming language: Python Objective: To evaluate password strength and help users create more secure passwords.
The following program checks:
Password length.
Uppercase letters (A–Z).
Lowercase letters (a–z).
Numbers (0–9).
Special characters (@, #, $, etc.).*/

import string

def password_checker():

    print("=" * 45)
    print("       PASSWORD STRENGTH CHECKER")
    print("=" * 45)

    password = input("Enter your password: ")

    score = 0

    # Check password length
    if len(password) >= 8:
        score += 1
        print("Length: Passed")
    else:
        print("Length: Failed (Minimum 8 characters)")

    # Check uppercase letters
    if any(c.isupper() for c in password):
        score += 1
        print("Uppercase letters: Passed")
    else:
        print("Uppercase letters: Failed")

    # Check lowercase letters
    if any(c.islower() for c in password):
        score += 1
        print("Lowercase letters: Passed")
    else:
        print("Lowercase letters: Failed")

    # Check numbers
    if any(c.isdigit() for c in password):
        score += 1
        print("Numbers: Passed")
    else:
        print("Numbers: Failed")

    # Check special characters
    if any(c in string.punctuation for c in password):
        score += 1
        print("Special characters: Passed")
    else:
        print("Special characters: Failed")

    print("-" * 45)

    # Display password strength
    if score <= 2:
        print("Password Strength: WEAK")
    elif score <= 4:
        print("Password Strength: MEDIUM")
    else:
        print("Password Strength: STRONG")

    print("Your Score:", score, "/ 5")
    print("=" * 45)


password_checker()
