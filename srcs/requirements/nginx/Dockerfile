FROM debian:bookworm

# install nginx through debian's apt-get
RUN apt-get update && apt-get install -y --no-install-recommends \
nginx \
openssl

# make the cert needed to fufill tls requirement
# 16/12/26: there might be a better solution than this through debian wiki. need to test.
RUN mkdir -p /etc/ssl/private /etc/ssl/certs
openssl \
req -x509 \
-newkey rsa:2048 \
-keyout inception.key \
-out certificate.crt \
-days 365 \
-nodes \
-addext "subjectAltName=DNS:42.fr,DNS:lyanga.42.fr" \
-addext "basicConstraints=critical,CA:FALSE" \
-addext "extendedKeyUsage=serverAuth"

# copy contents to the place where nginx uses them.
COPY conf/nginx.conf /etc/nginx/nginx.conf
COPY index.html /var/www/html/index.html 

# expose this port
EXPOSE 8080
ENTRYPOINT ["nginx", "-g", "daemon off;"]