[[DevSecOps]]


## Open SSL command Line

#Decrypt
```
openssl aes-256-cbc -d -a -pbkdf2 -in encrypted_secretfile -out secrets.txt
```
![[Pasted image 20260331111215.png]]

#Encrypt 
```
openssl aes-256-cbc -a -pbkdf2 -in secrets.txt -out secrets.txt.enc
```

#iterations
```
openssl aes-256-cbc -a -pbkdf2 -iter 2500 -in secrets.txt -out secrets_2500.txt.enc
```
increase the amount of time take to decrypt the file
