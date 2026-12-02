# Reading Notes — Lab 16.1

## Article 1: Avoiding Cross-Origin Issues (dev.to)
- What CORS is: (Cross-Origin Resource Sharing) is a security feature used by browsers to stop shady languages, normally Javascript, from making requests to different urls without permission.
- Why the error happens: The error happens because the request from data comes from a different domain or subdomain that the API doesn't allow.
- Fix 1 + its trade-off: The backend must tell the browser which origins are allowed. The trade-off for this fix is that it triggers a preflight request that asks the server if it can do the OPTIONS request. If the server doesn't respond to the preflight request, the main request is never sent.
- Fix 2 + its trade-off: Avoiding CORS altogether by serving the frontend and backend from the same domain or routing the API through a proxy. The trade-off is finding a hosting provider that is able to support a Full-Stack project.
- One thing that surprised me: That postman doesn't trigger CORS errors.