# Reading Notes — Lab 16.1

## Article 1: Avoiding Cross-Origin Issues (dev.to)
- What CORS is: (Cross-Origin Resource Sharing) is a security feature used by browsers to stop scripts on one site from making requests to different urls without permission.
- Why the error happens: The error happens because the request from data comes from a different domain or subdomain that the API doesn't allow.
- Fix 1 + its trade-off: The backend must tell the browser which origins are allowed. The trade-off for this fix is that it triggers a preflight request that asks the server if it can do the OPTIONS request. If the server doesn't respond to the preflight request, the main request is never sent. Also the upkeep. You have to keep the list of allowed origins up to date, and "*" can't be used together with credentials.
- Fix 2 + its trade-off: Avoiding CORS altogether by serving the frontend and backend from the same domain or routing the API through a proxy. The trade-off is finding a hosting provider that is able to support a Full-Stack project.
- One thing that surprised me: That postman doesn't trigger CORS errors.


## Article 2: Dev Environment for CORS & Live APIs (wisp.blog)
- Fix 1 + its trade-off: Use Vite's built-in proxy feature. The trade-off is that it only works with Vite's dev server.
- Fix 2 + its trade-off: Using Browser extensions. The trade-off is that this is a quick solution only meant for testing and debugging.
- Which fix is best long-term, and why: Use server side CORS config. It is the best long term because the browser is the one asking for permission and the server gives permission. I originally thought a proxy was the long-term fix but it only exists in dev. Server-side CORS is the permanent one since you control the backend.
- What it says about .env: It says that it stores the API address in a variable like `VITE_API_URL` and suggest pushing a `.env.example` file for the team to see.


## Video: React Proxy | Easiest Fix to CORS Error
- Where the proxy setting goes: When using React App add the proxy to your `package.json` or when using VITE add it to the `config` file. 
- What URL I fetch after adding it: I fetch just the path, like /api/users, and the dev server forwards it to Express
- Trade-off (when does this NOT help?): Since the proxy lives in the dev server it only helps when the dev server is running . It doesn't help when the app is live, when they live on different sites or when another app calls the API.