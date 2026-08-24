# Level 3
Username: krypton3

Password: CAESARISEASY

ssh -p 2231 krypton3@krypton.labs.overthewire.org


# Concept - Caesar Encryption
As mentioned on their page, Caesar encryption is a type of encryption where each letter is replaced by another one. It's simple compared to the encryption methods we have nowadays, but it's also worth knowing as a cybersecurity/crypto enthusiast. 


Every encryption has its key, which is a set of characters/one character used to encrypt the plain text. We don't have the key but we have the encryption script. So we can try to brute force the guess by executing our own script. Let's begin!


# Solution
We'll start by creating a temporary directory and link the keyfile and get the ciphertext of the password. 

Run:

mktemp -d

cd /tmp/tmp.whatever numbers you are given

ln -s /krypton/krypton2/keyfile.dat


By that, we would have created a symbolic link for the keyfile that's used for encryption. 

chmod 777 .

/krypton/krypton2/encrypt /etc/krypton_pass/krypton3

You can run ls to see that we currently have two files: ciphertext and keyfile.dat

So what do we now? After we got the ciphertext, we should try to figure out the original by brute force. Let's write and create the script to do this:


nano ./scrip.sh

Write in it this code:

    #!/bin/bash
    
    ciphertext="PUT_YOUR_CIPHERTEXT_HERE"
    
    for shift in $(seq 0 25); do
        
        plain_alphabet=$(echo {A..Z} | tr -d ' ')
        shifted_alphabet=$(echo ${plain_alphabet:$shift}${plain_alphabet:0:$shift})
        
        result=$(echo "$ciphertext" | tr "$plain_alphabet" "$shifted_alphabet")
        
        echo "Shift $shift: $result"
    done


Then press Ctrl+o, enter to save and ctrl+x to exit.

Make it executable using:

chmod +x ./.scrip.sh

Execute it:

./script.sh

Figure out the password by seeing the only english readable text:

<img width="516" height="458" alt="image" src="https://github.com/user-attachments/assets/ebec0c7e-4f46-4f2d-a8c8-5cce3613b9d8" />


CAESARISEASY!😋😍🎯

    
# Voila! 🎉
