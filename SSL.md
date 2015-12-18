Opret nøgler:

    openssl genrsa -des3 -out server.key 2048
    openssl rsa -in server.key -out server.key.insecure
    mv server.key server.key.secure
    mv server.key.insecure server.key
    openssl req -new -key server.key -out server.csr

Country Name (2 letter code) [AU]:DK

State or Province Name (full name) [Some-State]:Copenhagen

Locality Name (eg, city) []:Copenhagen

Organization Name (eg, company) [Internet Widgits Pty Ltd]:os2geo

Organizational Unit Name (eg, section) []:geo

Common Name (e.g. server FQDN or YOUR name) []:geo.os2geo.dk

Email Address []:admin@os2geo.dk

A challenge password []:

An optional company name []:

    cat server.crs

Bestil hos ssls.com og indtast server.csr
Modtag email med crt

    nano server.crt

Kopier certifikatfilerne til serveren og dan pem fil

    cat server.key geo_os2geo_dk.crt COMODORSADomainValidationSecureServerCA.crt COMODORSAAddTrustCA.crt > geo.os2geo.dk.pem

Kopier til ssl bibliotek:
    
    cp geo.os2geo.dk.pem /etc/ssl/private/.

Test på https://www.ssllabs.com/ssltest/analyze.html

Opdater HAProxy

    add-apt-repository ppa:vbernat/haproxy-1.5
    apt-get update
    apt-get install haproxy