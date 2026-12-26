# OFC Temp

[ofc.land](https://ofc.land) sends every address to [Instagram](https://www.instagram.com/ofc.land) for now.

## How it works

There is no app to run. The redirect is in the Apache config on the server, in `/etc/apache2/sites-available/ofc.land-le-ssl.conf`:

```
RewriteEngine on
RewriteRule ^ https://www.instagram.com/ofc.land [R=302,QSD,L]
```

Pushing to this repo changes nothing on the live site. It was an Express server on port 3140 until December 2026.
