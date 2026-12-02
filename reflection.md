# Lab 16.1 Reflection — Full-Stack Integration Analysis

## 1. CORS Explained
CORS (Cross-Origin Resource Sharing) is a security feature used by browsers to stop scripts on one site from making requests to different urls without permission. Since the frontend and backend apps run on different ports, the browser sees two different origins regardless of it coming from the `localhost`. If the API doesn't send the permission header, the browser blocks the response. One strategy a developer could use to resolve a CORS issue during local deployment is using server-side CORS config. With this strategy the developer is able to have exact control, but the origin list has to be kept up to date. Doing this will allow it to work in production also. Another strategy is using a dev proxy, like in React. Using React's dev server forwards `/api` calls to Express, so the browser only sees one origin. Doing it this way, will only working the dev server.

## 2. Environment Management

## 3. Data Fetching Trade-offs