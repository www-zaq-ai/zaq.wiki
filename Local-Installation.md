A local installation is not meant to be used in a live environment, this is meant to provide a quick way to test Zaq on your own computer.

### Prerequisites:
- MacOS / Unix based operating system
- Docker Desktop (underlying use of `docker` and `docker compose` commands)

### Start
Open a terminal and run the following (Copy, Paste and press Enter):

```cmd
mkdir zaq && cd zaq && curl -O https://raw.githubusercontent.com/www-zaq-ai/zaq/refs/heads/main/zaq-local.sh && chmod +x zaq-local.sh && ./zaq-local.sh
```

#### what it does
- Creates a folder named `zaq`
- Move into that folder
- Download the [installer script](https://raw.githubusercontent.com/www-zaq-ai/zaq/refs/heads/main/zaq-local.sh)
- Makes it executable
- Runs the script

Once the app is running, you can open http://localhost:4000 on your browser

### Commands
Stop displaying logs: `Ctrl+C` (the app will keep running on the background).  
Stop the application: First, stop displaying logs then type `docker compose stop`

To display logs again or restart a stopped application: Go into the Zaq folder created (if you left it) and run `./zaq-local.sh` again