# traefik
## Self-Signed Certificate
### Self-Signed-Certificate BRANCH

Generate a self-signed certificate:

```
mkdir -p certs
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout certs/local.key -out certs/local.crt \
  -subj "/CN=*.docker.localhost"
  ```

  Create a directory for dynamic configuration and add a TLS configuration file:

  ```
mkdir -p dynamic
cat > dynamic/tls.yml << EOF
tls:
  certificates:
    - certFile: /certs/local.crt
      keyFile: /certs/local.key
EOF
  ```

