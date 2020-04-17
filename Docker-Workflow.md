To test out new features or deploy in `production`:

1. pull latest code
2. `docker build --no-cache . -t chemreg`
3. `docker run -p xxxx:8080 -d -l chemreg-ui --restart=unless-stopped chemreg` <- where xxxx is any port you want the container to run on