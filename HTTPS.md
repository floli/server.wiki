# HTTPS

To enable https for your domain, place certificate and key at the following locations:
```
/home/$user/$domain/ssl/$domain.cert
/home/$user/$domain/ssl/$domain.key
```
e.g.
```
/home/flo/centershock.net/ssl/centershock.net.cert
/home/flo/centershock.net/ssl/centershock.net.key
```
HTTPS will be enabled at the next config generation cycle.

**IMPORTANT:** Don't forget to set your key's permissions to something NOT world- and group readable, e.g. user `chmod go-rw key`.

If you want to use a SSL chain file, place it in ```/home/$user/$domain/ssl/chain.pem```. This will result in a ```SSLCACertificatePath``` statement with the appropriate file for your virtual host.

## Forward to HTTPS
To make all website visitors use HTTPS create a ```.htaccess``` file in ```pub/```

```
Header set Strict-Transport-Security "max-age=3600; includeSubDomains"

RewriteEngine on
RewriteCond %{HTTPS} off
RewriteRule ^(.*)$ https://%{HTTP_HOST}/$1 [R=301,L]
```

