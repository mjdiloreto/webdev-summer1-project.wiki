As a simple prototype of the app, I developed the following:

1. [A simple Node.js server to host the backend API calls to the Yelp API.](https://github.com/mjdiloreto/webdev-summer1-yelper-helper/releases/tag/POC)
This was necessary because the API does not support CORS, so OPTIONS requests were failing due to them not having the Authorization header.

2. [A single page React Client that displays a hardcoded search for coffee in Boston.](https://github.com/mjdiloreto/webdev-summer1-project/releases/tag/POC)

3. [The skeleton of a Spring server that uses JPA and MySQL to represent domain objects.](https://github.com/mjdiloreto/webdev-summer1-yelper-helper-spring-server/releases/tag/POC) The only implemented object is for photos from the Yelp Api.