### Synchronization
By default, synchronisation with a 
[Calibre Content Server (CCS)](https://manual.calibre-ebook.com/server.html) 
is with the main Calibre Library. Simply set up the connection details in settings and map 
the Library to a Bookshelf. Optionally set a download folder. A menu entry on the main menu 
provides synchronisation control. You will need to restart the app to make this menu item visible.

### Virtual Libraries on Calibre
This option will be replaced by a standard Calibre plugin in the next NTMB release.

~~To install the optional code into CCS which provides Virtual Library support, see 
[Calibre AJAX extension](https://github.com/tfonteyn/NeverTooManyBooks/blob/dev/app/src/main/java/com/hardbacknutter/nevertoomanybooks/sync/calibre/ajax_additions.py).
If your CCS is running on Linux then it's straightforward. If you're using the CCS binary
on Windows you will need to either run the development CCS or do the compilation manually. 
Both are [documented](https://manual.calibre-ebook.com/develop.html) 
but are not suited for casual users.
My advice is to run your CCS on a raspberry-pi (or similar NAS devices).
Note that this has become partially obsolete as the same functionality can be organised by
applying filters on the book-list. Use what suits you best.~~

### Creating a self-signed CA and server certificate

The below was tested on a linux system, but all [openssl](https://docs.openssl.org/master/man1/openssl/)
commands should work equally well on Windows. If you have any problems, feel free to open an issue.

```bash
# Generate a self-signed CA certificate
# name: "ca" -> pick anything you like, for home use this does not matter
# Public Key: 4096-bit RSA key
# Valid for 10 years

openssl req -x509 -newkey rsa:4096 -nodes \
  -keyout ca.key \
  -out ca.crt \
  -days 3650 \
  -subj "/CN=ca"

# Generate a certificate REQUEST for the Calibre server
# Set the CN to the fully qualified name of the server: ccs.home
# i.e. "ccs" as the hostname, and "home" as the domain. Replace with your own values.
# Public Key: 2048-bit RSA key

openssl req -newkey rsa:2048 -nodes \
  -keyout calibre_server.key \
  -out calibre_server.csr \
  -subj "/CN=ccs.home"

# Create the desired extensions for the server certificate.
# This will provide the SubjectAlternativeName.
# The below uses 'cat'; or use an editor if preferred (without the first and last line)
# The file name: "calibre_san.ext"
# DNS.1: the fully qualified server name, identical as from the step above
# IP.1:  optional if you have a DNS server
#        MANDATORY if there is no DNS server
#        Replace with your own value.

cat <<EOF > calibre_san.ext
authorityKeyIdentifier=keyid,issuer
basicConstraints=CA:FALSE
keyUsage = digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth
subjectAltName = @alt_names

[alt_names]
DNS.1 = ccs.home
IP.1 = 192.168.0.202
EOF

# Sign the server certificate using the CA
# Valid for 10 years

openssl x509 -req \
  -in calibre_server.csr \
  -CA ca.crt \
  -CAkey ca.key \
  -CAcreateserial \
  -out calibre_server.crt \
  -days 3650 \
  -extfile calibre_san.ext

# Remove the certificate request, no longer needed

rm calibre_server.csr

# Create the chained certificates:

cat calibre_server.crt ca.crt > calibre_server_chain.pem

# To review the certificates:

openssl x509 -in ca.crt -text -noout
openssl x509 -in calibre_server.crt -text -noout

```

In the output check the Validity and X509v3 Subject Alternative Name sections for server name and IP

On the Calibre Content Server, use (adapt the path as needed):
```
Path to the SSL certificate file: /home/calibre/calibre_server_chain.pem
Path to the SSL private key file: /home/calibre/calibre_server.key

```

In NTMB Calibre settings, import the CA certificate: `ca.crt`.

The ULR will now depend on having a DNS server and/or using the host or IP:
Use the port you defined in the Calibre Content Server.

- If you have a DNS server:  `https://ccs.home:9443`
- If not, then you must use: `https://192.168.0.202:9443`

Don't forget to import the `ca.crt` in your browser if you want to use the CSS there as well.

### Running Calibre Content Server on a Linux box.
This guide is a quick how-to for the advanced user. It's assumed you know your way around 
`Linux`, `systemd`, `firewalld` and related technology.

A more or less standard systemd service file for calibre: `calibre-server.service`
```ini
[Unit]
Description=Calibre Content Server
After=network-online.target
Wants=network-online.target
 
[Service]
Type=simple
User=calibre
Group=calibre
ExecStart=/usr/bin/calibre-server \
    --disable-use-bonjour \
    --enable-auth \
    --userdb=/home/calibre/users.db \
    --listen-on=192.168.0.202 \
    --port=9443 \
    --ssl-keyfile=/home/calibre/calibre_server.key \
    --ssl-certfile=/home/calibre/calibre_server_chain.pem \
    --log=/home/calibre/log/server.log \
    "/home/calibre/library"

[Install]
WantedBy=multi-user.target

```

Copy the service file to `/etc/systemd/system/`
and enable/start the service with:
```bash
sudo systemctl enable calibre-server
sudo systemctl start calibre-server
```

Open a port on the firewall:
```bash
sudo firewall-cmd --add-port=9443/tcp
sudo firewall-cmd --runtime-to-permanent
```

If you want to use Apache in front of Calibre, configure `mod_proxy_html`
by editing `/etc/httpd/conf/httpd.conf`. Use fully qualified hostnames instead of IP's
if you use a DNS server.
```apacheconf
<VirtualHost _default_:8443>
    ServerName 192.168.0.202:8443
    
    SSLProxyEngine on

    # Proxy Pass to Calibre Content Server on port 9443
    ProxyPass / https://192.168.0.202:9443/
    ProxyPassReverse / https://192.168.0.202:9443/
    SSLCertificateFile /home/calibre/calibre_server_chain.pem
    SSLCertificateKeyFile /home/calibre/calibre_server.key
</VirtualHost>
```