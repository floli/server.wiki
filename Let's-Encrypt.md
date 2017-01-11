# Let's Encrypt

See also: [HTTPS](HTTPS)

The official letsencrypt client can't be used since it required root privileges. There are a number of alternative ACME clients. This tutorial uses [acme-tiny](https://github.com/diafygi/acme-tiny) and follows its README.

Replace ```DOMAIN``` with your domain, e.g. ```xgm.de```.

1. ```git clone https://github.com/diafygi/acme-tiny```
2. ```cd DOMAIN/ssl```
3. Create keys and certificate signing request (CSR)

    ```
    openssl genrsa 4096 -out account.key
    openssl genrsa 4096 -out DOMAIN.key
    openssl req -new -sha256 -key DOMAIN.key -subj "/CN=DOMAIN" > DOMAIN.csr
    ```
    Dont't forget to make both keys readable only for the user: ```chmod go= DOMAIN.key```
4. Create directory for the challenge

    ```
    mkdir -p ../pub/.well-known/acme-challenge
    ```
5. Sign certificate

    ```
    python ~/acme-tiny/acme_tiny.py --account-key account.key --csr DOMAIN.csr --acme-dir ../pub/.well-known/acme-challenge > DOMAIN.cert
   ```
6. Wait for Apache to be restarted (at the moment: tell root to restart)

## Multiple domains per certificate

Create a configuration ```DOMAIN.conf```
```
[req]
distinguished_name = req_distinguished_name
req_extensions = v3_req
prompt = no

[req_distinguished_name]
CN = primary.domain

[v3_req]
subjectAltName = @alt_names

[alt_names]
DNS.1 = primary.domain
DNS.2 = secondary.domain
```

Now use that file to create the CSR:
```
openssl req -new -out DOMAIN.csr -key DOMAIN.key -config DOMAIN.conf
```
and proceed as usual.

## TODO

1. Make rebuildConfig to automatically restart apache DONE

2. Make apache to react graceful to faulty certificates

3. Write script to automate that in a cronjob.

## How it should look like
```
flindner@astarte ~/xgm.de/ssl % openssl genrsa 4096 -out account.key
Generating RSA private key, 4096 bit long modulus
..........................................++
.......................++
e is 65537 (0x10001)

flindner@astarte ~/xgm.de/ssl % openssl genrsa 4096 -out xgm.de.key
Generating RSA private key, 4096 bit long modulus
......................................++
.............................++
e is 65537 (0x10001)

flindner@astarte ~/xgm.de/ssl % chmod go= xgm.de.key

flindner@astarte ~/xgm.de/ssl % openssl req -new -sha256 -key xgm.de.key -subj "/CN=xgm.de" > xgm.de.csr

flindner@astarte ~/xgm.de/ssl % mkdir -p ../pub/.well-known/acme-challenge

flindner@astarte ~/xgm.de/ssl % python ~/software/acme-tiny/acme_tiny.py --account-key account.key --csr xgm.de.csr --acme-dir ../pub/.well-known/acme-challenge > xgm.de.cert
Parsing account key...
Parsing CSR...
Registering account...
Registered!
Verifying xgm.de...
xgm.de verified!
Signing certificate...
Certificate signed!

flindner@astarte ~/xgm.de/ssl % ll
-rw-r--r-- 1 flindner flindner 2118 Nov  6 12:39 xgm.de.cert
-rw-r--r-- 1 flindner flindner 1582 Nov  6 12:38 xgm.de.csr
-rw------- 1 flindner flindner 3247 Nov  6 12:37 xgm.de.key
```