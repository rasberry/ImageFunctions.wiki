# Encrypt #

## Usage ##
```
 Encrypt or Decrypts the pixels of an image
 Note: (text) is escaped using RegEx syntax so that passing binary data is possible. Also see -raw option
 -d                           Enable decryption (default is to encrypt)
 -p (text)                    Password used to encrypt / decrypt image
 -pi                          Ask for the password on the command prompt (instead of -p)
 -raw                         Treat password text as a raw string (shell escaping still applies)
 -iv (text)                   Initialization Vector - must be exactly 16 bytes
 -test                        Print out any specified (text) inputs as hex and exit

```

## Examples ##
|  | toes | zebra |
|--|------|-------|
| -p 1234 | ![Encrypt-toes-1](img/Encrypt-toes-1.png "Encrypt-toes-1") | ![Encrypt-zebra-1](img/Encrypt-zebra-1.png "Encrypt-zebra-1") |
| -d -p 1234 | ![Encrypt-toes-2](img/Encrypt-toes-2.png "Encrypt-toes-2") | ![Encrypt-zebra-2](img/Encrypt-zebra-2.png "Encrypt-zebra-2") |
