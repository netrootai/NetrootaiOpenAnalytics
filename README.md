# Netroot AI Open Analytics

Open Analytics for the Netroot AI free edition.

## Install Netroot AI

Install Netroot AI and configure its APT repository:

```bash
curl -fsSL https://netrootai.app/install.sh | sudo bash
```

After installation, open [**http://127.0.0.1:3005**](http://127.0.0.1:3005) on the installed machine. Adjust the port if you configured a different one.

For a remote Linux server, create an SSH tunnel from your computer:

```bash
ssh -L 3005:127.0.0.1:3005 USER@SERVER_IP
```

Leave the tunnel open and visit <http://127.0.0.1:3005>.

## Manage the package

After repository setup, use APT to manage Netroot AI:

| Action | Command |
| --- | --- |
| Refresh available package information | `sudo apt update` |
| Install Netroot AI | `sudo apt install netrootai` |
| Upgrade Netroot AI | `sudo apt install --only-upgrade netrootai` |
| View installed and available versions | `apt policy netrootai` |
| List available versions | `apt list -a netrootai` |
| Show package details | `apt show netrootai` |
| Remove Netroot AI | `sudo apt remove netrootai` |

The documented removal procedure retains application data.

## Manage the running application

| Action | Command |
| --- | --- |
| Check status | `systemctl status netrootai --no-pager` |
| Start | `sudo systemctl start netrootai` |
| Stop | `sudo systemctl stop netrootai` |
| Restart | `sudo systemctl restart netrootai` |
| Show recent logs | `sudo journalctl -u netrootai -n 100 --no-pager` |
| Follow logs live | `sudo journalctl -u netrootai -f` |
| Check application health | `curl -fsS http://127.0.0.1:3005/api/health` |

See the [installation guide](installation%20guide.md) and
[Netroot AI documentation](https://netrootai.app/docs) for configuration and
public HTTPS deployment instructions.
