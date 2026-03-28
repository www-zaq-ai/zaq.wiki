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

### Supported commands
| Action | Command | Note |
| ------ | ------- | ---- |
|_Stop displaying logs_ | Keyboard: Ctrl+C | the app will keep running on the background |  
| _Stop the application_ | `docker compose stop` | Stop displaying logs first |  
| _Display logs again (restart if stopped)_ | `./zaq-local.sh` | Do it inside the `zaq` folder created |

### How to update
If your version of Zaq (locate it at the bottom of the left sidebar) is lower than the most recent release, you can update it easily:   
Go inside the zaq folder and run `docker compose pull`

⚠️ make sure to restart the application after that to run the last version

**Spotted a problem?** Open an issue in Github