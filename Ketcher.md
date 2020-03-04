GitHub:  https://github.com/epam/ketcher  
Website: https://lifescience.opensource.epam.com/ketcher/index.html  


Ketcher is a web-based chemical-structure editor. We implement the use of Ketcher by way of docker. To get Ketcher running in the applicaition:

1. `docker pull chemicalcuration/ketcher:latest`
2. `docker run -p xxxx:9966 chemicalcuration/ketcher:latest` where `xxxx` is the port number that you want to serve Ketcher.
3. Ensure that you have an .env file with the Ketcher URL set.