# Post-Quantum-Cryptography (PQC)

PQC (post-quantum-cipher) hardening
for SSL using elliptic curve cryptography w/ key-sizes >= 384
to exchange the symmetric-key of at least 256 bits.

P-384, e.g. ECDH `secp384r1` is considered equivalent to RSA ~7680 bits,
see [ssllabs](https://www.ssllabs.com).

To utilize at least P-384, the server certificate should also 
use at least 384 bits, see our [Let's Encrypt Configuration](90-letsencrypt.md).

In case RSA is being used, key-sizes >= 6144 bits
are still considered safe - perhaps use 8192 bits.
See [OpenSSH Usage](92-openssh.md).

## Check Supported Cipher

### OpenSSL Supported

Consider using OpenSSL >= 3.5.

#### Curves
```
openssl ecparam -list_curves
```

#### Cipher
```
openssl ciphers -v 'ALL:!NULL:!ADH:!EXP:!LOW:!SSLv2:!TLSv1'
```

### HAProxy

Refine `/etc/haproxy/haproxy.cfg` SSL configuration

```
global
    # PQC (post-quantum-cipher): 2026-12-06
    ssl-default-bind-options ssl-min-ver TLSv1.3 no-tls-tickets
    ssl-default-bind-ciphers ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256

    # Server-side defaults
    ssl-default-server-options ssl-min-ver TLSv1.3

    # Option A: Weak due to P-256 usage
    #ssl-default-bind-ciphersuites   TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256:TLS_AES_128_GCM_SHA256
    #ssl-default-server-ciphersuites TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256:TLS_AES_128_GCM_SHA256
    #ssl-default-bind-curves         X25519MLKEM768:SecP256r1MLKEM768:X25519:P-384:P-256
    #ssl-default-server-curves       X25519MLKEM768:SecP256r1MLKEM768:X25519:P-384:P-256

    # Option B: Strong w/ P-384/P-512 usage: Government / NSS (CNSA 2.0-aligned)
    ssl-default-bind-ciphersuites    TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256
    ssl-default-server-ciphersuites  TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256
    # openssl cipher provider: `openssl ecparam -list_curves` (SecP384r1MLKEM768 not yet supported)
    ssl-default-bind-curves          secp384r1:secp521r1:SecP256r1MLKEM768:P-384:P-521
    ssl-default-server-curves        secp384r1:secp521r1:SecP256r1MLKEM768:P-384:P-521
    # haproxy cipher provider:
    #   ssl-default-bind-curves      SecP384r1MLKEM1024
    #   ssl-default-server-curves    SecP384r1MLKEM1024
```

### Test Webserver
Use `nmap` script [ssl-enum-ciphers.nse](https://github.com/nmap/nmap/blob/master/scripts/ssl-enum-ciphers.nse).

```
nmap --script ssl-enum-ciphers -p 443 localhost
```
