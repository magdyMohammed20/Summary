(1) why security matters
--------------------------
==> a default local MongoDB install may run with NO authentication, so anyone who reaches the port can read and delete everything
==> many real incidents came from exposed databases (port 27017 open to the internet, no auth, ransom attacks)
==> security is layers, not one setting: authentication + authorization + network + encryption + auditing + safe application code

(2) the main layers
---------------------
authentication     who are you?                    (users, passwords, certificates)
authorization      what can you do?                (roles and privileges, RBAC)
network            who can reach the server?       (bindIp, firewall, VPN, IP allow list)
encryption         can others read the data?       (TLS in transit, encryption at rest, field level)
auditing           who did what?                   (audit log)
application        is my code safe?                (injection, secrets, least privilege)

(3) authentication
--------------------
==> proves the identity of the client
==> default mechanism: SCRAM (SCRAM-SHA-256 on 4.0 and later, a salted challenge-response, the password is not sent in clear)
==> other mechanisms: x.509 certificates, and LDAP / Kerberos / OIDC (usually Enterprise or Atlas, check the docs for your edition and version)
==> replica set / sharded cluster members authenticate each other with a keyFile or x.509
==> enable it in the config file mongod.conf:
    security:
      authorization: enabled
==> or the older flag: mongod --auth
==> after enabling it, a connection without credentials can connect but can do almost nothing

(3.1) the localhost exception
-------------------------------
==> when auth is enabled and there are NO users yet, you can create the FIRST admin user from localhost
==> create that user first, then the exception closes
    use admin
    db.createUser({
      user: "admin",
      pwd: passwordPrompt(),            // prompts instead of writing the password in the command history
      roles: [ { role: "userAdminAnyDatabase", db: "admin" }, "readWriteAnyDatabase" ]
    })
==> users are created in an "authentication database" (usually admin for admins)

(4) authorization (RBAC)
--------------------------
==> role-based access control: a user gets roles, a role is a set of privileges (action + resource)
==> principle of least privilege: give each user only what it needs
==> built-in roles (common ones):
    read                    read all non-system collections of one database
    readWrite               read and write in one database
    dbAdmin                 manage indexes, stats, collections of one database (not users)
    userAdmin               create users and roles in one database
    dbOwner                 readWrite + dbAdmin + userAdmin for one database
    readAnyDatabase         read on all databases
    readWriteAnyDatabase    read and write on all databases
    userAdminAnyDatabase    manage users on all databases
    clusterAdmin / clusterMonitor   cluster management / monitoring
    root                    superuser: avoid it for daily work
==> check the docs for the full list and the exact privileges

(5) create users (example for your app)
-----------------------------------------
use test
db.createUser({
  user: "appUser",
  pwd: passwordPrompt(),
  roles: [ { role: "readWrite", db: "test" } ]
})

// a read-only user for reports
db.createUser({
  user: "reportUser",
  pwd: passwordPrompt(),
  roles: [ { role: "read", db: "test" } ]
})

==> your NestJS app should use appUser, NOT the admin user
==> a reporting tool should use reportUser

(6) manage users
------------------
db.getUsers()                                                     // list users of the current db
db.getUser("appUser")                                             // one user with its roles
db.grantRolesToUser("appUser", [ { role: "dbAdmin", db: "test" } ])
db.revokeRolesFromUser("appUser", [ { role: "dbAdmin", db: "test" } ])
db.changeUserPassword("appUser", passwordPrompt())
db.dropUser("reportUser")
==> db.auth("appUser", passwordPrompt()) logs in inside an open shell session
==> connect with credentials: mongosh "mongodb://appUser@localhost:27017/test?authSource=test"
==> authSource is the database where the user was created (use admin for admin users)

(7) custom roles (more precise than built-in)
-----------------------------------------------
use test
db.createRole({
  role: "usersReader",
  privileges: [
    { resource: { db: "test", collection: "users" }, actions: [ "find" ] }
  ],
  roles: []
})
db.createUser({ user: "support", pwd: passwordPrompt(), roles: [ "usersReader" ] })

==> this user can only run find on test.users: no insert, update or delete, and no other collection
==> use custom roles when the built-in roles give too much

(8) network security
----------------------
==> bind only to the interfaces you need, in mongod.conf:
    net:
      bindIp: 127.0.0.1             // local only (the safe default for development)
      port: 27017
==> if the app is on another server, bind to the private network IP, never to 0.0.0.0 without a firewall
==> close port 27017 to the public internet: use a firewall, security group, or private network (VPC / VPN)
==> allow only the application servers to connect
==> change the default port is NOT real security (only hides it from simple scans)
==> Atlas: use the IP Access List, private endpoints / VPC peering, and never leave 0.0.0.0/0 open in production

(9) encryption
----------------
in transit (TLS/SSL):
==> encrypts the traffic between the app and the database and between the cluster members
==> config: net.tls.mode: requireTLS with a certificate and CA file
==> connection string: ?tls=true
==> without TLS the data and credentials cross the network readable (a risk on any non-local network)

at rest:
==> encrypts the files on disk, so a stolen disk or backup is unreadable
==> native encryption at rest is an Enterprise feature (WiredTiger encryption), and Atlas encrypts disks by default
==> on Community you can use disk / volume encryption from the operating system or the cloud provider

field level (client side):
==> Client-Side Field Level Encryption (CSFLE): the app encrypts chosen fields BEFORE sending them, the server never sees the clear value
==> Queryable Encryption: encrypted fields that can still be searched with some query types (newer, check the docs for version and supported queries)
==> use it for very sensitive fields: national id, card data, health data
==> keys are kept in a key management service (KMS), not in the database

(10) password and secrets handling
------------------------------------
==> never hard-code the connection string or password in the code or in git
==> read it from environment variables or a secrets manager:
    MONGODB_URI=mongodb://appUser:***@localhost:27017/test?authSource=test
==> in NestJS use @nestjs/config and keep .env out of git (.gitignore)
==> special characters in the password must be URL-encoded inside the connection string
==> use different users and passwords for dev, staging and production
==> rotate passwords when someone leaves the team or when a leak is suspected

(11) NoSQL injection (application layer)
------------------------------------------
==> a classic bug: passing user input straight into a query
    // body: { "email": "a@b.com", "password": { "$ne": "" } }
    db.users.findOne({ email: req.body.email, password: req.body.password })
==> { "$ne": "" } means "not empty", so the password check passes for ANY password
==> defenses:
    - validate the input type: email and password must be STRINGS (class-validator @IsString() in NestJS DTOs, or Zod)
    - use a ValidationPipe with whitelist: true and forbidNonWhitelisted: true
    - strip keys that start with $ or contain a dot from user input (express-mongo-sanitize, or your own check)
    - never pass req.body directly as a filter
    - never store plain passwords: hash with argon2 or bcrypt, and compare the hash (not in the query)
==> avoid $where and server-side JavaScript with user input
==> you can disable server-side JavaScript if you don't use it: security.javascriptEnabled: false
==> in Mongoose, enable sanitizeFilter: mongoose.set("sanitizeFilter", true) to wrap user filters with $eq (check your Mongoose version)

(12) schema validation is NOT security
----------------------------------------
==> your $jsonSchema validator (and additionalProperties: false) protects DATA SHAPE: it rejects bad documents
==> it does NOT control who can read or write: that is authentication + authorization
==> use both: roles for access, validation for integrity
==> a user with the dbAdmin role can change or bypass the validator (collMod), so don't give it to the app user

(13) auditing and monitoring
------------------------------
==> the audit log records authentication events, user management, and (if configured) reads and writes
==> auditing is an Enterprise feature (Atlas has database auditing on higher tiers): check the docs
==> on Community: use the normal logs, monitor failed logins and unusual traffic, and log in your application
==> use alerts on: failed authentications, new users created, connections from unknown IPs

(14) other hardening items
----------------------------
==> run mongod as a dedicated non-root operating-system user
==> restrict file permissions on the data directory, config file, and keyFile
==> keep MongoDB updated with security patches
==> turn off what you don't use (for example the HTTP interface is already removed in modern versions)
==> take backups, encrypt them, test restoring them, and keep them away from the same server
==> use a separate user for backups (the backup role) and for monitoring (clusterMonitor)
==> do not expose MongoDB tools like Compass or mongosh to the internet: connect through a VPN or SSH tunnel

(15) checklist for production
-------------------------------
==> [ ] authorization enabled
==> [ ] admin user created, not used by the app
==> [ ] app user with the least roles (readWrite on its own database only)
==> [ ] bindIp limited, firewall closed to the public internet
==> [ ] TLS enabled
==> [ ] disk / at-rest encryption on
==> [ ] secrets in env vars or a secrets manager, not in git
==> [ ] input validated and sanitized in the application
==> [ ] backups encrypted and tested
==> [ ] logs and alerts on failed logins
==> [ ] MongoDB version kept up to date

(16) common mistakes
----------------------
==> running without authentication and with the port open to the internet
==> using the root or admin user inside the application
==> binding to 0.0.0.0 with no firewall
==> committing the connection string with the password to GitHub
==> passing req.body into queries without validation
==> storing passwords as plain text
==> giving dbOwner or readWriteAnyDatabase to application users
==> opening Atlas to 0.0.0.0/0 "just to test" and leaving it
==> forgetting authSource in the connection string and getting an authentication failed error

(17) comparison with PostgreSQL
---------------------------------
==> PostgreSQL also uses roles and GRANT, pg_hba.conf for network and auth rules, SSL for TLS, and row level security
==> Mongo uses roles and privileges on databases and collections, bindIp and firewall for network, and TLS
==> the ideas are the same: least privilege, closed network, encrypted traffic, and safe queries

(18) in Mongoose / NestJS
---------------------------
==> MongooseModule.forRootAsync({
      inject: [ConfigService],
      useFactory: (config: ConfigService) => ({ uri: config.get("MONGODB_URI") })
    })
==> keep MONGODB_URI in .env (not in git), and use a user like appUser
==> app.useGlobalPipes(new ValidationPipe({ whitelist: true, forbidNonWhitelisted: true, transform: true }))
==> hash passwords with argon2 or bcrypt before saving
==> turn off autoIndex in production and give the app user no dbAdmin role, so index changes go through migrations