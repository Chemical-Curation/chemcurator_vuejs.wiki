[Website](https://chemaxon.com/products/marvin-js)

MarvinJS is a web-based chemical-structure editor. We implement the use of MarvinJS webservices by way of Docker. To get MarvinJS running in the application:

1. Go to Chemaxon and create an account [here](https://pass.chemaxon.com/login).
2. Pull the docker image from Chemaxon
    * Go [here](https://chemaxon.com/products/marvin-js/download).
    * Click on the "DOCKER" tab near the middle of the page.
    * This link will give you the commands to pull the image after you log into the repository with your public API key, then
    * `docker pull hub.chemaxon.com/cxn-docker-release/chemaxon/mjs-webservice:latest`
3. The user license is pinned to the `#workshop_chemreg` channel in Slack, download it from there and put it in the "marvin" directory at the root of this repository.
4. To build the image, use the `Dockerfile` in the "marvin" directory:
    * `cd marvin`
    * `docker build --tag marvin .`
5. Run the Dockerfile as a container
    * `docker run -d -p xxxx:8080 --name marvin marvin` 
    * where `xxxx` is the port number that you want to serve MarvinJS.
6. Ensure that you have an .env file with the Marvin URL set at port `xxxx`.
    * `VUE_APP_MARVIN_URL=http://localhost:xxxx`