# OpenSSH

## Server

`/etc/ssh/sshd_config`

```
PasswordAuthentication no
KbdInteractiveAuthentication no
```

## OpenSSH Key Update from 4096 bits to 8192 bits and sha2 512 bits
Roughly a decade ago, I advised to use 4096 RSA keys w/ sha2 256 bits,
back then it was considered overkill :)

Today I advise to use RSA 8192 keys w/ sha2 512 bits,
giving a little overhead above 6144 bits (safe).

Please create it via openssh as follows (w/ your username ofc - maybe add a ' (2)' suffix) :

```
ssh-keygen -t rsa-sha2-512 -b 8192 -a 24 -C "user@host" -f ~/.ssh/id_rsa_user
```

This also adds 24 rounds for your local private key encryption instead of 16 rounds.
And of course, please use a strong passphrase.


