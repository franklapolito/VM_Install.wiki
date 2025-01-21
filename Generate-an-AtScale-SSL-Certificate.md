# Generate an AtScale SSL Certificate
***
### 2 options for Certificates
* **Self Signed Certificate:** No need for infosec involvement, this certificate type will get you up and running quickly. However, you must import the certificate into EACH laptop in order for BU tools to accept AtScale. You can later upgrade to an Enterprise CA Signed Certificate.
* **Enterprise CA Signes Certificate:** Typically managed by the infosec team, these are certs where the CA is already installed into the laptops. No end user configuration is required.

### AtScale Cert
* Common Name must match the fully qualified hostname
* Subject Alternative Name (SAN) must match domain.