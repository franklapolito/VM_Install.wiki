# Installing AtScale
***
### Creating A Values File
AtScale's configuration settings are defined in the `values.yml` file included in its Helm chart. If you need to change any settings from the defaults, you must create a new YAML file that contains only those settings and their new values. When you run the installer, the values defined in this file override the ones defined in `values.yml`.

For a first-time install, AtScale recommends creating an override file with the following settings:

`global:`   
`  ingressDomain: subdomain.domain.com`   
`   `   
`  atscale:`   
`    # Set the certificate for TLS deployment.`   
`    # For deployment, include the certificate and key in base64 format.`   
`    tls:`    
`      # If you have a secret which you've created manually, define it here.`    
`      # !Important: Defining existingSecret will override the tlsCrt and tlsKey`    
`      existingSecret: ""`    
`      tlsCrt: ""`    
`      tlsKey: ""`

* **`ingressDomain`:** The ingress domain for the AtScale cluster. If you enable TLS, this should be the same as the domain defined in your certificate (see `tlsCrt` below).    
* **`existingSecret`:** Your manually-created TLS secret, if available.  
* **`tlsCrt`:** The base64 encoded value of your TLS certificate file.  
* **`tlsKey`:** The base64 encoded value of your TLS certificate key.  

### Installing
Once you have any necessary configuration defined, you can install AtScale. Open a terminal window and run the following:    
`helm install atscale oci://docker.io/atscaleinc/atscale --version <version> -n <namespace> --create-namespace -f <override_file>`
    
Where:
* **`<version>`** is the version of AtScale to install; for example, 2024.1.1.    
* **`<namespace>`** is the namespace in which you want to install AtScale.   
* **`<override_file>`** is the values override file you created above.    
    
For Example:
`helm install atscale oci://docker.io/atscaleinc/atscale --version 2024.9.0 -n atscale --create-namespace -f ./values.yaml`

### Configuring your DNS:    
After installing AtScale, you must configure your DNS. This will require either the IP address or hostname of the `atscale` service.    
    
To obtain this information, open a terminal window and run the following command:    
 `kubectl get service -n atscale nginx`    
_(You can then use the returned value to create either an A record if the value is an IP address) or a CNAME record if the value is a hostname)._
