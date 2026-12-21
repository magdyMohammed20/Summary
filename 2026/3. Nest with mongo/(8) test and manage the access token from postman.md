(1) test and manage the access token from postman
---------------------------------------------------

- Click Environments in the left sidebar (or the "No Environment" dropdown at the top right) and choose Create Environment.

- Name it nest local.

- Add two variables:
    baseUrl: http://localhost:3000
    access_token: (empty)

- Save, then select nest local in the dropdown at the top right. Without a selected environment, the variables won't resolve.

- Save the token automatically after login
    - Open your POST /auth/login request.
    - Open the Scripts tab, then the Post-response (older versions: Tests) section.
    - paste this

        const body = pm.response.json();

        if (pm.response.code === 200 && body.access_token) {
        pm.environment.set("access_token", body.access_token);
        console.log("access_token saved");
        }


- Send the login request once. Open the environment, and access_token should now hold the token.

- Set the collection to use it for every request
    - Click the three dots next to your collection (nest_mongo_tutorial) and choose Edit, or just click the collection name.
    - Open the Authorization tab.
    - Set Auth Type to Bearer Token.
    - In Token, type: {{access_token}}
    - save


- Make the requests inherit it
    - Open each request (get all users, get user by id, update, delete) and go to its Authorization tab.
    - Set Auth Type to Inherit auth from parent. This is the default for new requests, but check yours, because your screenshot shows a manual Authorization header on the request.
    - Delete the manual Authorization header in the Headers tab. A request-level header overrides the inherited one, and that one has an old token.
    - For the register and login requests, set Auth Type to No Auth, because they don't need a token.


- Use baseUrl (optional but handy)
    - Change the request URLs from http://localhost:3000/users to: {{baseUrl}}/users