(1) the idea
--------------
==> CORS (Cross-Origin Resource Sharing) = the server tells the BROWSER which other origins may read its responses
==> origin = scheme + host + port
    http://localhost:3000   (API)
    http://localhost:3001   (frontend)  -> different port = different origin
==> by default the browser's same-origin policy blocks your frontend from reading the API response
==> only browsers enforce it: curl, Postman and server-to-server calls are not affected
==> so "works in Postman, fails in the browser" often means CORS

(2) same origin or not (compared with http://localhost:3000)
--------------------------------------------------------------
    http://localhost:3000/users    same        (path does not matter)
    https://localhost:3000         different   (scheme)
    http://localhost:3001          different   (port)
    http://127.0.0.1:3000          different   (host)

(3) simple request and preflight
----------------------------------
==> simple request (for example a plain GET): sent directly, then the browser checks the response headers
==> preflight: the browser first sends OPTIONS to ask for permission
==> preflight happens with: an Authorization header, Content-Type: application/json, PATCH, PUT, DELETE
==> flow:
    1. OPTIONS /users/1   Origin, Access-Control-Request-Method, Access-Control-Request-Headers
    2. server answers 204 with Access-Control-Allow-... headers
    3. allowed -> the browser sends the real PATCH
       not allowed -> the real request is never sent

(4) the headers
-----------------
    Access-Control-Allow-Origin        which origin may read the response
    Access-Control-Allow-Methods       which methods are allowed (preflight)
    Access-Control-Allow-Headers       which request headers are allowed (preflight)
    Access-Control-Allow-Credentials   cookies are allowed
    Access-Control-Max-Age             how long the browser may cache the preflight

(5) enable it in NestJS
-------------------------
    🗂️ main.ts
    -----------

    app.enableCors({
      origin: "http://localhost:3001",
      methods: ["GET", "POST", "PATCH", "DELETE"],
      allowedHeaders: ["Content-Type", "Authorization"],
    });

==> put it before app.listen()
==> nothing to install: it is built in
==> app.enableCors() with no options allows EVERY origin: avoid that for a real app
==> write the origin exactly: no trailing slash, no path

(6) origins from .env
-----------------------
    🗂️ .env
    --------

    CORS_ORIGIN=http://localhost:3001,http://localhost:5173

    🗂️ config/env.validation.ts  (change this line)
    ------------------------------------------------

    CORS_ORIGIN: Joi.string().default("http://localhost:3001"),

    🗂️ main.ts
    -----------

    const config = app.get(ConfigService);
    const origins = config
      .getOrThrow<string>("CORS_ORIGIN")
      .split(",")
      .map((o) => o.trim());

    app.enableCors({ origin: origins });

==> the old .uri() rule rejects a comma-separated list, so it is removed
==> in production list only your real frontend addresses

(7) frontend request
----------------------
    const res = await fetch("http://localhost:3000/users", {
      headers: { Authorization: `Bearer ${token}` },
    });

==> no CORS setting is needed in the frontend for a Bearer token
==> do NOT add Access-Control-Allow-Origin to the request: it is a RESPONSE header
==> mode: "no-cors" is not a fix: your code cannot read the response

(8) cookies (only if you use them later)
------------------------------------------
    server:  app.enableCors({ origin: origins, credentials: true });
    client:  fetch(url, { credentials: "include" });

==> with credentials, the origin cannot be "*"
==> the cookie's own SameSite and Secure settings still apply
==> cookie login also needs CSRF protection

(9) test it
-------------
# preflight from an allowed origin
curl -i -X OPTIONS http://localhost:3000/users \
  -H "Origin: http://localhost:3001" \
  -H "Access-Control-Request-Method: GET" \
  -H "Access-Control-Request-Headers: authorization"
==> expect 204 and Access-Control-Allow-Origin: http://localhost:3001

# same command with Origin: http://evil.example
==> expect no Access-Control-Allow-Origin header
==> in the browser: DevTools -> Network and Console show the CORS error

(10) what CORS is not
-----------------------
==> not authentication: keep your AuthGuard
==> not a firewall: curl can still call your API
==> not full CSRF protection: a simple request can still reach the server, the browser only hides the response

(11) common mistakes
----------------------
==> trailing slash: http://localhost:3001/
==> mixing localhost and 127.0.0.1
==> forgetting Authorization in allowedHeaders
==> forgetting a method such as PATCH or DELETE
==> origin "*" together with credentials
==> not restarting the API after changing .env
==> a proxy or server in front of the API also adding CORS headers (duplicates fail)
