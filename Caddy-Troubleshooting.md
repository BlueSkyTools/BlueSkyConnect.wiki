## CADDY LOGS

Checking the logs may reveal the issue:

`docker logs caddy`

You may also start and stop the Docker instance:

`docker stop caddy`

`docker start caddy`


## CADDY Restarting because it can't get a refeshed cert

If you want to use a Let's Encrypt certificate you now have to update your DNS CAA records. 
You'll need to add a record like:

`bluesy.example.com. IN CAA 0 issue "letsencrypt.org".`

The Lets Encrupt CAA documentation page 342 might help explain more.

https://letsencrypt.org/docs/caa/