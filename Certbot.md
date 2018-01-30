https://www.digitalocean.com/community/tutorials/how-to-use-certbot-standalone-mode-to-retrieve-let-s-encrypt-ssl-certificates

`certbot certonly --standalone --preferred-challenges http -d libris.xyz`

Results:
`IMPORTANT NOTES:
 - Congratulations! Your certificate and chain have been saved at:
   /etc/letsencrypt/live/libris.xyz/fullchain.pem
   Your key file has been saved at:
   /etc/letsencrypt/live/libris.xyz/privkey.pem
   Your cert will expire on 2018-04-29. To obtain a new or tweaked
   version of this certificate in the future, simply run certbot
   again. To non-interactively renew *all* of your certificates, run
   "certbot renew"`

# Convert to keystore.h12
`openssl pkcs12 -export -in fullchain.pem \
-inkey privkey.pem \
-out keystore.p12 \
-name libris \
-CAfile chain.pem `

https://www.heydari.be/spring-boot-application-secured-by-a-lets-encrypt-certificate/
Will rollback eveything and use nginx but it was a good try.

# Local keystore generation self sign:
`keytool -genkey -alias libris -storetype PKCS12 -keyalg RSA -keysize 2048 -keystore keystore.p12 -validity 3650 \
-dname "CN=Florin Grozea, OU=Libris" \
-keypass libris \
-storepass libris`

