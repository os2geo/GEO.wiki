Kopier certifikatfilerne til serveren og dan pem fil

    cat server.key geo_os2geo_dk.crt COMODORSADomainValidationSecureServerCA.crt COMODORSAAddTrustCA.crt > geo.os2geo.dk.pem

Test på https://www.ssllabs.com/ssltest/analyze.html

Opdater HAProxy

    add-apt-repository ppa:vbernat/haproxy-1.5
    apt-get update
    apt-get install haproxy