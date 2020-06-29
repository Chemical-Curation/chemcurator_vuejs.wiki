[GitHub](https://github.com/epam/ketcher) | [Website](https://lifescience.opensource.epam.com/ketcher/index.html)

Ketcher is a web-based chemical-structure editor. We implement the use of Ketcher by way of Docker. To get Ketcher running in the application:

1. navigate to location of Dockerfile `cd ketcher/`
2. `docker build --tag ketcher .`
2. `docker run -d -p xxxx:8002 --name ketcher ketcher` where `xxxx` is the port number that you want to serve Ketcher.
3. Ensure that you have an .env file with the Ketcher URL set.
    * `VUE_APP_KETCHER_URL=http://localhost:xxxx`
