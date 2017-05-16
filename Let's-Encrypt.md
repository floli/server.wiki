# Let's Encrypt

See also: [HTTPS](HTTPS)

The official letsencrypt client can't be used since it required root privileges. There are a number of alternative ACME clients. This tutorial uses [acme-tiny](https://github.com/diafygi/acme-tiny) and follows its README. A forked version of```acme-tiny``` is installed in ```/usr/local/acme-tiny```

Replace ```DOMAIN``` with your domain, e.g. ```xgm.de```.

1. ```cd DOMAIN/ssl```
2. Create keys and certificate signing request (CSR)

    ```
    openssl genrsa -out account.key 4096
    openssl genrsa -out DOMAIN.key 4096
    openssl req -new -sha256 -key DOMAIN.key -subj "/CN=DOMAIN" -out DOMAIN.csr
    ```

3. Create directory for the challenge

    ```
    mkdir -p ../pub/.well-known/acme-challenge
    ```
4. Sign certificate

    ```
    python /usr/local/acme-tiny/acme_tiny.py --account-key account.key --csr DOMAIN.csr --acme-dir ../pub/.well-known/acme-challenge > DOMAIN.cert
    ```

5. Add the Let's Encrypt trust chain:
    ```
    wget https://letsencrypt.org/certs/lets-encrypt-x3-cross-signed.pem
    wget https://letsencrypt.org/certs/letsencryptauthorityx3.pem
    cat lets-encrypt-x3-cross-signed.pem >> DOMAIN.cert
    cat letsencryptauthorityx3.pem >> DOMAIN.cert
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

## Renew certificate
Let's Encrypt certificates have a very limited, they need to renewed regularly. To renew use ```letsencrypt-renew domain.tld``` which does all the steps above. Note, that for the time, you still need to create the CSR and the key as well as the challenge directory.
Example
```
% letsencrypt-renew xgm.de
Parsing account key...
Parsing CSR...
Registering account...
Already registered!
Verifying xgm.de...
xgm.de verified!
Signing certificate...
Certificate signed!
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100  1647  100  1647    0     0  33923      0 --:--:-- --:--:-- --:--:-- 34312
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100  2013  100  2013    0     0  44711      0 --:--:-- --:--:-- --:--:-- 45750
```

## How it should look like
```
flindner@astarte ~/xgm.de/ssl % openssl genrsa -out account.key 4096
Generating RSA private key, 4096 bit long modulus
..........................................++
.......................++
e is 65537 (0x10001)

flindner@astarte ~/xgm.de/ssl % openssl genrsa -out xgm.de.key 4096
Generating RSA private key, 4096 bit long modulus
......................................++
.............................++
e is 65537 (0x10001)

flindner@astarte ~/xgm.de/ssl % openssl req -new -sha256 -key xgm.de.key -subj "/CN=xgm.de" -out xgm.de.csr

flindner@astarte ~/xgm.de/ssl % mkdir -p ../pub/.well-known/acme-challenge

flindner@astarte ~/xgm.de/ssl % python /usr/local/acme-tiny/acme_tiny.py --account-key account.key --csr xgm.de.csr --acme-dir ../pub/.well-known/acme-challenge > xgm.de.cert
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

## Automate the process
this is an example how the process could be automated using a systemd timer.

```
% cat software/bin/letsencrypt-renew-xgm.de.sh
#!/bin/sh

set -e

python ~/software/acme-tiny/acme_tiny.py --account-key account.key --csr xgm.de.csr --acme-dir ../pub/.well-known/acme-challenge > xgm.de.cert

cat lets-encrypt-x3-cross-signed.pem >> xgm.de.cert
cat letsencryptauthorityx3.pem >> xgm.de.cert
```
```
% cat .config/systemd/user/letsencrypt-xgm.de.service
[Unit]
Description=Renew certificate for xgm.de

[Service]
Type = oneshot
WorkingDirectory = /home/flindner/xgm.de/ssl
ExecStart = /home/flindner/software/bin/letsencrypt-renew-xgm.de.sh
```
```
% cat .config/systemd/user/letsencrypt-xgm.de.timer  
[Unit]
Description=Timer to renew xgm.de certificate

[Timer]
OnCalendar = monthly
AccuracySec = 1h

[Install]
WantedBy=default.target
```
```
% systemctl --user enable letsencrypt-xgm.de.timer
```
Ask root to enable linger, as described in [[User Processes]]