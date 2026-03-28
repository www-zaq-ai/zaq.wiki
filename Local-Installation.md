A local installation is not meant to be used in a live environment, this is meant to provide a quick way to test Zaq on your own computer.

It only works on Unix based system: MacOS and Linux distributions

To proceed, open a terminal and run the following commands (Copy, Paste and press Enter):

```cmd
mkdir zaq && cd zaq && curl -O https://raw.githubusercontent.com/www-zaq-ai/zaq/refs/heads/main/zaq-local.sh && chmod +x zaq-local.sh && ./zaq-local.sh
```
Once running, you can open http://localhost:4000 on your browser

### commands
Stop displaying logs: `Ctrl+C` (the app will keep running on the background).  
Stop the application: First, stop displaying logs then type `docker compose stop`

To display logs again or restart a stopped application: Go into the Zaq folder created (if you left it) and run `./zaq-local.sh` again