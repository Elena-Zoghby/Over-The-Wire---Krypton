# Level 4
Username: krypton4

Password: BRUTE

ssh -p 2231 krypton4@krypton.labs.overthewire.org


# Concept - Frequency Analysis & Encryption
Similar to the previous level, but here we don't know the mechanism of encryption used. We have, however, some useful information. Like, we know that we have 3 encrypted files with the same key (same mechanism) and we have hints. 

First, apart from the fact that they used the same key, they also told us to use frequency analysis. In american english, or in any language, there are characters that are more common than others. I browsed for the frequency of characters of the american english, and found that the most repeated character is E, then T, etc...


So with that being said, we should count the number of times each character is repeated in the encrypted text. If the most repeated one is Q, then Q resembles E. If the second most repeated character is O, then O resembles T. And so on...

Let's begin!


# Solution
First, go to the directory we'll be working in: 

cd /krypton/krypton3/


ls -a


Now you see the files : HINT1 HINT2 README found1 found2 found3 krypton4


I first read the Hints and README files. Do so by running cat <filename>

Now, we'll count the frequency of each character:

for i in {A..Z}; do cat found1 found2 found3 | tr -cd $i | wc -c | tr -d '\n'; printf " $i \n"; done | sort -nr


This outputs them sorted:

<img width="1181" height="483" alt="image" src="https://github.com/user-attachments/assets/f74dcd89-2a12-4f48-a1e3-dbbccb3aed89" />

So the most common letter is S which resembles E.

Now let's replace these characters in order of their occurrence and the american english letters'. Run:

cat krypton4 | tr 'SQJUBNGCDZVWMYTXKELAFIORHP' 'EATSORNIHCLDUPYFWGMBKVXQJZ'

And you'll get:

WELLD ONETH ELEVE LFOUR PASSW ORDIS BRUTE


Well done the level four password is BRUTE.

Enjoy!!!!!

# Voila! 🎉
