# World portal link check - 2026-07-30

## Authenticated portal pages

- `/` -> `200` text/html 54297 bytes OK
- `/launcher.html` -> `200` text/html 27276 bytes OK
- `/index.html` -> `200` text/html 9280 bytes OK
- `/world.html` -> `200` text/html 54297 bytes OK
- `/tree.html` -> `200` text/html 17167 bytes OK
- `/changelog.html` -> `200` text/html 141697 bytes OK
- `/storage.html` -> `200` text/html 16553 bytes OK
- `/ecosystem.json` -> `200` application/json 62736 bytes OK

## Summary

- BROKEN: 20
- OK: 125
- OK_PRIVATE_GITHUB: 39
- Total links checked: 184

## Broken

- `ERR` http://10.0.0.91:3027 -> curl: (28) Connection timed out after 15001 milliseconds :: 
- `ERR` http://127.0.0.1:18789 -> curl: (7) Failed to connect to 127.0.0.1 port 18789 after 0 ms: Couldn't connect to server :: 
- `ERR` http://127.0.0.1:3027 -> curl: (7) Failed to connect to 127.0.0.1 port 3027 after 0 ms: Couldn't connect to server :: 
- `ERR` http://atlas:3027 -> curl: (7) Failed to connect to atlas port 3027 after 0 ms: Couldn't connect to server :: 
- `ERR` http://atlas:3027/ -> curl: (7) Failed to connect to atlas port 3027 after 0 ms: Couldn't connect to server :: 
- `ERR` http://atlas:8095 -> curl: (7) Failed to connect to atlas port 8095 after 0 ms: Couldn't connect to server :: 
- `ERR` http://atlas:9119 -> curl: (7) Failed to connect to atlas port 9119 after 0 ms: Couldn't connect to server :: 
- `ERR` http://localhost:8080 -> curl: (7) Failed to connect to localhost port 8080 after 0 ms: Couldn't connect to server :: 
- `ERR` https://10.0.0.38 -> curl: (7) Failed to connect to 10.0.0.38 port 443 after 3098 ms: Couldn't connect to server :: 
- `ERR` https://100.71.165.80:9443 -> curl: (35) OpenSSL/3.0.13: error:0A000438:SSL routines::tlsv1 alert internal error :: 
- `ERR` https://atlas:9443 -> curl: (7) Failed to connect to atlas port 9443 after 0 ms: Couldn't connect to server :: 
- `404` https://drewbefree.github.io/recap-agents/ -> https://drewbefree.github.io/recap-agents/ :: text/html; charset=utf-8 9115 <!DOCTYPE html> <html>   <head>     <meta http-equiv="Content-type" content="tex
- `404` https://github.com/DrewBeFree/firecrawl -> https://github.com/DrewBeFree/firecrawl :: text/html; charset=utf-8 325426         <!DOCTYPE html> <html   lang="en"      data-color-mode="auto" data-light
- `404` https://github.com/DrewBeFree/firecrawl/blob/main/README.md -> https://github.com/DrewBeFree/firecrawl/blob/main/README.md :: text/html; charset=utf-8 325717         <!DOCTYPE html> <html   lang="en"      data-color-mode="auto" data-light
- `404` https://github.com/DrewBeFree/interactive-setup -> https://github.com/DrewBeFree/interactive-setup :: text/html; charset=utf-8 325517         <!DOCTYPE html> <html   lang="en"      data-color-mode="auto" data-light
- `404` https://github.com/DrewBeFree/yes -> https://github.com/DrewBeFree/yes :: text/html; charset=utf-8 325354         <!DOCTYPE html> <html   lang="en"      data-color-mode="auto" data-light
- `404` https://github.com/DrewBeFree/yes/blob/main/README.md -> https://github.com/DrewBeFree/yes/blob/main/README.md :: text/html; charset=utf-8 325650         <!DOCTYPE html> <html   lang="en"      data-color-mode="auto" data-light
- `404` https://github.com/nesquena/hermes-webui/blob/main/README.md -> https://github.com/nesquena/hermes-webui/blob/main/README.md :: text/html; charset=utf-8 219847         <!DOCTYPE html> <html   lang="en"      data-color-mode="auto" data-light
- `ERR` ssh://drew@10.0.0.105 -> curl: (1) Protocol "ssh" not supported or disabled in libcurl :: 
- `ERR` ssh://drew@100.71.165.80 -> curl: (1) Protocol "ssh" not supported or disabled in libcurl :: 

## Needs manual interpretation

- None
