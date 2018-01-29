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