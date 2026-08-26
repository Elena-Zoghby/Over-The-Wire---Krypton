# Level 7
Username: krypton7

Password: LFSRISNOTRANDOM

ssh -p 2231 krypton7@krypton.labs.overthewire.org


# Concept - Repetitive Key
First of all, congrats on making it to this level! The concept here is also not very hard to understand, so stay with me and let's do it!

We've previously seen that when in order to encrypt a text, we need to use some sort of key that shifts the letters. In this level, the key and the plain text will be XORed together to produce a ciphertext. Also, the key is given to us and a file ready to encrypt what we give it.

The key is produced by some 'random' generator they mentioned on the website. So this makes us wonder if it's random, then how are going to guess the correct password? Lucky for us, they gave us a hint file stating that the key is not really random, rather it's periodic. So if we can read the key somehow, we can identify the repetitive characters in it, we can get the true non-repetitive key that's encrypting our text.

Our job is to try and identify the key in a way, then xor it (add/shift alphabetically) with the encrypted password to get the decrypted and true password.


# Solution
First, let's create a temporary directory, since only there we can create and run files:

    krypton6@krypton:/krypton/krypton6$ mkdir /tmp/useme
    krypton6@krypton:/krypton/krypton6$ cd /tmp/useme
    krypton6@krypton:/tmp/useme$ ln -s /krypton/krypton6/keyfile.dat
    krypton6@krypton:/tmp/useme$ ls
    keyfile.dat


Now, we're going to generate a plain text made up of repetitive A in order to catch the repetition of the key:

    krypton6@krypton:/tmp/useme$ python3 -c "print( 'A'*100)" > f1
    krypton6@krypton:/tmp/useme$ ls
    f1  keyfile.dat
    krypton6@krypton:/tmp/useme$ cat f1
    AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
    krypton6@krypton:/tmp/useme$ /krypton/krypton6/./encrypt6 f1 f2
    krypton6@krypton:/tmp/useme$ ls
    f1  f2  keyfile.dat
    krypton6@krypton:/tmp/useme$ cat f2
    EICTDGYIYZKTHNSIRFXYCPFUEOCKRNEICTDGYIYZKTHNSIRFXYCPFUEOCKRNEICTDGYIYZKTHNSIRFXYCPFUEOCKRNEICTDGYIYZ

f2 is the cipher and f1 is the plain text.

Now, it's clear what the key pattern is:

    EICTDGYIYZKTHNSIRFXYCPFUEOCKRN


Having the key, and the password for krypton7 🤫, we're going to retrieve the original password by also performing XOR on the encrypted text and the key we have. XOR is similar to addition which in terms of alphabet is just shifting the letters:

Python script:

<img width="743" height="125" alt="image" src="https://github.com/user-attachments/assets/4e6042af-f5ff-4da2-ac36-87080dcc7014" />

Write this in decry.py:

    key='EICTDGYIYZKTHNSIRFXYCPFUEOCKRN'
    passw='PNUKLYLWRQKGKBE'
    pt=''
    for i in range(len(passw)):
        tmp=ord(passw[i]) - ord(key[i])
        if tmp<0:
            tmp+=26
        tmp+=ord('A')
        pt+= chr(tmp)
    print(pt)


Now, run the script:

    python3 decry.py

And you have the password: LFSRISNOTRANDOM

I tried logging in krypton7 just maybe we still have something:

<img width="635" height="269" alt="image" src="https://github.com/user-attachments/assets/f9b6a2ca-e235-4176-b90b-a16e8bb37d3f" />


# CONGRATS!!!!!!🔥❤️🌈💥🥳
