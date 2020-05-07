[Website](https://chemaxon.com/products/marvin-js)

MarvinJS is a web-based chemical-structure editor. We implement the use of Ketcher by way of Docker. To get MarvinJS running in the application:

1. `docker pull chemicalcuration/marvin:latest`
2. `docker run -p xxxx:8002 chemicalcuration/marvin:latest` where `xxxx` is the port number that you want to serve MarvinJS.
3. Ensure that you have an .env file with the Marvin URL set.

### Docker image

The zip file `marvinjs-20.11.0-all.zip` and the `.cxl` license was provided by Chris Grulke. Extracted and put int o an `httpd` container which is pushed to the URL at `chemicalcuration`. Edits were made to the `index.html` and `css/index.css` files for sizing concerns.