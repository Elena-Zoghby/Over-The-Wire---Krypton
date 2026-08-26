# Level 6
Username: krypton6

Password: RANDOM

ssh -p 2231 krypton6@krypton.labs.overthewire.org


# Concept - Guess Key Length
In this level, we should try to guess the key length. So it's a little harder then the previous ones, but it's solution becomes very clear once you guess the key length.

For this level, I used a website to analyze the cipher text and predict the key length. So it won't be hard for us to work through this one!


# Solution
Go to: https://f00l.de/hacking/vigenere.php

Input the text from either files, found1 or found2. Then click crack to crack the key length.

I got different predictions and the most possible one is key of length 18. I tried it but it didn't work. So I tried multiple numbers and found out that the key length is 9 !!!!

Knowing it is 9, I extracted the key which at first wasn't clear till I fixed it to:

keylength

Now, having this key, I deciphered the password and got RANDOM

And this is the password!🔥

# Voila! 🎉
