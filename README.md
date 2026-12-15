*This project has been created as part of the 42 curriculum by lyanga.*

# inception

---

## relevant links for learning docker for the time being
https://www.docker.com/101-tutorial/
https://www.docker.com/trainings/
https://courses.mooc.fi/org/uh-cs/courses/devops-with-docker

> from arosado on slack:
>>> I wrote a glossary with all the keywords in a book and wrote a couple of dockerfiles. I learn how to use the cli by reading the docs and once you learn how debugging a container works + for intance, setting a redundant infinite entrypoint and then accessing the container and testing for ad long as I want, ex: tail -f /dev/null is a game changer and u unlock docker skills without frustrating yourselve of having to build and stop and build and stop

## guidelines

A README.md file must be provided at the root of your Git repository. Its purpose is
to allow anyone unfamiliar with the project (peers, staff, recruiters, etc.) to quickly
understand what the project is about, how to run it, and where to find more information
on the topic.

The README.md must include at least:

• The very first line must be italicized and read: This project has been created as part of the 42 curriculum by <login1>[, <login2>[, <login3>[...]]].

• A “Description” section that clearly presents the project, including its goal and a brief overview.

• An “Instructions” section containing any relevant information about compilation, installation, and/or execution.

• A “Resources” section listing classic references related to the topic (documen-
tation, articles, tutorials, etc.), as well as a description of how AI was used —
specifying for which tasks and which parts of the project.

➠ Additional sections may be required depending on the project (e.g., usage
examples, feature list, technical choices, etc.).

** Any required additions will be explicitly listed below.**

• A Project description section must also explain the use of Docker and the sources
included in the project. It must indicate the main design choices, as well as a
comparison between:
◦ Virtual Machines vs Docker
◦ Secrets vs Environment Variables
◦ Docker Network vs Host Network
◦ Docker Volumes vs Bind Mounts

## anatomy of a generic(?) dockerfile(?)
```dockerfile
# FROM (normally from the service directly, but bc of subject restriction we have to start with debian penultimate)
# debian bookworm is penultimate stable, atm (dec 13 2026) trixie/debian 13 is current stable
FROM debian:bookworm

# run commands
# install packages, use --no-install-recommends to avoid optional 'recommended' pkgs that apt installs by default 
RUN apt-get update && apt-get install -y --no-install-recommends \
nginx  
# and other services

# copy custom configs and initialization scripts
COPY conf/nginx.conf /etc/nginx/nginx.conf
COPY tools/entrypoint.sh /usr/local/bin/entrypoint.sh
RUN chmod +x /usr/local/bin/entrypoint.sh

# use either ENTRYPOINT or CMD to start up the containers
ENTRYPOINT ["nginx", "-g", "daemon off;"]
```

### Side-by-Side Behavior

| Feature | `CMD` | `ENTRYPOINT` |
| :--- | :--- | :--- |
| **Role** | Default command or default flags | Fixed container executable |
| **Effect of `docker run <img\> <args\>`** | **Overwrites** `CMD` entirely | **Appends** `<args>` to `ENTRYPOINT` |
| **When both are used** | Acts as default arguments to `ENTRYPOINT` | Runs first, receiving `CMD` as its arguments |
| **Overriding at runtime** | Easy (`docker run <img\> bash`) | Requires an explicit flag (`docker run --entrypoint bash <img\>`) |


### nginx and tls

what's tls?
- transport layer security
> The TLS protocol aims primarily to provide security, including privacy (confidentiality), integrity, and authenticity through the use of cryptography, such as the use of certificates, between two or more communicating computer applications. It runs in the presentation layer and is itself composed of two layers: the TLS record and the TLS handshake protocols.

what is a ssl certificate?
> An SSL certificate is a Digital certificate that can be used for authentication of a website, and it creates a secure connection between client and web server. When a certificate is installed it makes the website from HTTP to HTTPS.
tldr its the security certificates that verify that this is the real site, because people can manipulate a url to head to a different site instead

### how to make ssl certificate
[How to Generate a Self-Signed Certificate Using OpenSSL?](https://www.ssldragon.com/how-to/openssl/create-self-signed-certificate-openssl/)
[debian wiki/guide on making self-signed certs](https://wiki.debian.org/Self-Signed_Certificate)

[How to Enable TLS 1.3 in Nginx](https://www.howtoforge.com/how-to-enable-tls-13-in-nginx/)
needs directivces in server block:
-   ssl_certificate /path/to/your/certificate.crt;
-   ssl_certificate_key /path/to/your/private.key;
-   ssl_protocols TLSv1.2 TLSv1.3;
