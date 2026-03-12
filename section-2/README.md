# Section 2 – Troubleshooting: 502 Bad Gateway

## The problem

When I opened the app in the browser I got a 502 Bad Gateway error.

## What I found

I looked at the config files and found a port mismatch.

- `nginx.conf` was trying to connect to Node.js on port **8080**
- but `server.js` was actually running on port **3000**

Because nothing was listening on port 8080, Nginx could not get a response and returned 502.

## The fix

I changed one line in `nginx.conf`:

```nginx
# before
proxy_pass http://web:8080;

# after
proxy_pass http://web:3000;
```

## How to prevent this in the future

- Use an environment variable for the port so it is defined in one place
- Add a healthcheck in docker-compose so Docker can detect if the app is not responding
- Enable error logging in Nginx to see connection errors faster
- Add comments next to port numbers in config files so other developers know what they are for
