# Level 5
Username: krypton5

Password: CLEARTEXT

ssh -p 2231 krypton5@krypton.labs.overthewire.org


# Concept - Polyalphabetic🥸
The key now is not one letter, instead, it's a word of 6 letters. This is what's called Vigenere cipher. The words are encrypted using a key of multiple characters by shifting each letter of the plain text by that of the key. The key doesn't have to be of the same length as the text it's going to encrypt! 

Given the encrypted text and the fact that the key is 6 characters, this what we're going to do to guess the key:

As we previously saw, the letters in any language have a certain frequency of occurrence that describes how often this letter is repeated. Since E is the most repetitive letter in the american english, then by finding the most repeated letter in a position, we can assume that it is the shifted version of the original letter E. 

Since we have multiple positions, you might be wondering, do all of those correspond to E? Are we going to assume that this most repetitive letter at this position was originally E and find the key?

No, we're going to try multiple assumptions to see which one fits the encrypted text the most. Don't worry, this is going to be short. I saw a website that does this but decided to do it myself 😌


# Solution
First, go to the directory we'll be working in: 

cd /krypton/krypton4/

You can run ls to view the files available and read them by running cat

Short version:

Go to https://f00l.de/hacking/vigenere.php  and input the text from either files found1 or found2 and key size=6:

<img width="1101" height="462" alt="image" src="https://github.com/user-attachments/assets/9e96788c-dbb9-4777-861d-5b195238a75f" />


Now, having the key, input the encrypted password from krypton5 with the key frekey:

<img width="1033" height="467" alt="image" src="https://github.com/user-attachments/assets/66658ce0-1858-4779-8c6e-d6cb64dc3404" />

And the password is CLEARTEXT


Long version:


I first cleaned the files and dumped the clean versions in a temporary directory, since there is where we can create files.

Commands:

    krypton4@krypton:/krypton/krypton4$ mktemp -d
    
    krypton4@krypton:/krypton/krypton4$ touch /tmp/tmp.jLJ2mOWLtF/clean1.txt
    
    krypton4@krypton:/krypton/krypton4$ cat found1 | tr -cd 'A-Za-z' | tr 'a-z' 'A-Z' > /tmp/tmp.jLJ2mOWLtF/clean1.txt
    
    krypton4@krypton:/krypton/krypton4$ touch /tmp/tmp.jLJ2mOWLtF/clean2.txt
    
    krypton4@krypton:/krypton/krypton4$ cat found2 | tr -cd 'A-Za-z' | tr 'a-z' 'A-Z' > /tmp/tmp.jLJ2mOWLtF/clean2.txt
    
    krypton4@krypton:/krypton/krypton4$ wc -c /tmp/tmp.jLJ2mOWLtF/clean1.txt
    
    
    krypton4@krypton:/krypton/krypton4$ wc -c /tmp/tmp.jLJ2mOWLtF/clean2.txt


Now, having the clean files, we'll see the most repetitive letters in each (they are similar):

Commands:

Position 1, 7, 13:  

                    fold -w1 /tmp/tmp.jLJ2mOWLtF/clean1.txt | awk 'NR%6==1' | sort | uniq -c | sort -rn
                    fold -w1 /tmp/tmp.jLJ2mOWLtF/clean2.txt | awk 'NR%6==1' | sort | uniq -c | sort -rn

Position 2, 8, 14:  

                    fold -w1 /tmp/tmp.jLJ2mOWLtF/clean1.txt | awk 'NR%6==2' | sort | uniq -c | sort -rn
                    fold -w1 /tmp/tmp.jLJ2mOWLtF/clean2.txt | awk 'NR%6==2' | sort | uniq -c | sort -rn


Position 3, 9, 15:  

                    fold -w1 /tmp/tmp.jLJ2mOWLtF/clean1.txt | awk 'NR%6==3' | sort | uniq -c | sort -rn
                    fold -w1 /tmp/tmp.jLJ2mOWLtF/clean2.txt | awk 'NR%6==3' | sort | uniq -c | sort -rn

Now, the other positions also:


                    fold -w1 /tmp/tmp.jLJ2mOWLtF/clean1.txt | awk 'NR%6==4' | sort | uniq -c | sort -rn
                    fold -w1 /tmp/tmp.jLJ2mOWLtF/clean2.txt | awk 'NR%6==4' | sort | uniq -c | sort -rn



                    fold -w1 /tmp/tmp.jLJ2mOWLtF/clean1.txt | awk 'NR%6==5' | sort | uniq -c | sort -rn
                    fold -w1 /tmp/tmp.jLJ2mOWLtF/clean2.txt | awk 'NR%6==5' | sort | uniq -c | sort -rn



                    fold -w1 /tmp/tmp.jLJ2mOWLtF/clean1.txt | awk 'NR%6==0' | sort | uniq -c | sort -rn
                    fold -w1 /tmp/tmp.jLJ2mOWLtF/clean2.txt | awk 'NR%6==0' | sort | uniq -c | sort -rn


Now, the most common letters are, respectively: J V I O I C

Try freqeuncy analysis by replacing the J with E, you get that E was shifted by 5 positions in the first position and therefore the letter that shifted it was F (5th in alphabet as index). Also, try E with V, you get R. 

You can try multiple key choices but frekey is the only one that worked.

Decrypt the pass using this key and you get the original text:  CLEARTEXT.



PHEW!😮‍💨


# Voila! 🎉
