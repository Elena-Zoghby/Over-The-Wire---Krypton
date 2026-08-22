# Level 2
Username: krypton2

Password: ROTTEN

ssh -p 2231 krypton2@krypton.labs.overthewire.org


# Concept - ROT13 Encryption 🔁
As mentioned on the website, the password is in the file given to us but it's encrypted using ROT13. ROT13 is a type of encryption done by replacing each alphabet character by the one after it by 13 places: a --> n, b -->o, and else. 

What's so special about it then? There are 26 letters in the alphabet. When you shift a character by 13 places, you are shifting by half the number 26. If we do some math, we'll find that to retrieve the original text, we'd have to shift the cipher text by also 13 places!

In other words, the inverse of ROT13 is nothing but ROT13! Let's start: 👇


# Solution
Go to https://cryptii.com/pipes/rot13-decoder/ and input the contents of krypton2 file as they are.

You'll get output:  LEVEL TWO PASSWORD ROTTEN


So the password for krypton2 is ROTTEN. We did it! 👊


    
# Voila! 🎉
