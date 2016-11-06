# Let's Encrypt

See also: [HTTPS](HTTPS)

The official letsencrypt client can't be used since it required root privileges. There are a number of alternative ACME clients. This tutorial uses [acme-tiny](https://github.com/diafygi/acme-tiny) and follows its README.

Replace DOMAIN with your domain, e.g. "xgm.de".

1. ```git clone https://github.com/diafygi/acme-tiny```
2. ```cd DOMAIN/ssl```
3. Create keys and certificate signing request (CSR)

    ```
    openssl genrsa 4096 > account.key
    openssl genrsa 4096 > DOMAIN.key
    openssl req -new -sha256 -key DOMAIN.key -subj "/CN=DOMAIN" > DOMAIN.csr
    ```
4. Create directory for the challenge

    ```
    mkdir -p ../pub/.well-known/acme-challenge
    ```
5. Sign certificate

    ```
    python ~/acme-tiny/acme_tiny.py --account-key account.key --csr DOMAIN.csr --acme-dir ../pub/.well-known/acme-challenge > DOMAIN.cert
   ```
6. Wait for Apache to be restarted (at the moment: tell root to restart)

## TODO

1. Make rebuildConfig to automatically restart apache DONE

2. Make apache to react graceful to faulty certificates

3. Write script to automate that in a cronjob.