## Requirements

- Docker
- Docker Compose (>v2)
- SSH client (ssh-keygen command)
- Bash
q
NB: Currently, the only option to deploy the project is to use Docker Compose.

## Steps


```bash
# Clone the project
git clone https://github.com/h0lm0/pwnthemall.git
cd pwnthemall

# Make .env & update it as you want
cp .env.example .env

# Run it all !
bash pta-cli.sh compose up -b -e prod

# Or if you want to run the development environment
bash pta-cli.sh compose up -b -e dev
```

By default, Caddy proxy will be available on `0.0.0.0:443`, but as it automatically create SSL cert for `pwnthemall.local`, you may have an error on the SSL certificate of the website.
As remediation, you can simply add an entry for this domain name on your `/etc/hosts` file like this:

```bash
127.0.0.1   pwnthemall.local
```