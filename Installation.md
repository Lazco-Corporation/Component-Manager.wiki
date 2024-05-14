# Normal Installation

## Linux, MacOS
Copy and paste the following command to your terminal.
```bash
bash <(wget -qO- https://short.on-cloud.tw/cm-install-script)
```

For fish shell users:
```bash
wget -qO- https://short.on-cloud.tw/cm-install-script | bash
```

## Windows
Copy and paste the following command to Powershell.
```powershell
. { iwr -useb https://short.on-cloud.tw/cm-install-script-windows } | iex;
```

Supported Platforms
- *Linux*: x86_64
- *MacOS*: x86_64, arm64
- *Windows*: x86_64

<br/>

# Advance Installation / Contributing
## Linux, MacOS
### Requirements
- [Go (1.22)](https://go.dev/doc/install)
- [upx (4.2.3)](https://github.com/upx/upx/releases/latest)

### Installation Steps
Download the source files.
```bash
git clone https://github.com/lazco-studio/Component-Manager.git
```

Set the necessary environment variables.
```bash
# Create env folder
mkdir env

# Set GITHUB_TOKEN, replace "github_token" with your github token
echo "github_token" > env/GITHUB_TOKEN
```

Run the build script.
```bash
./build.sh
```

Then copy the executable file to `/usr/local/bin`.
```bash
sudo cp ./dist/cm-cli_linux_amd64 /usr/local/bin/cm
```

Grant execute permission for `/usr/local/bin/cm`.
```bash
sudo chmod +x /usr/local/bin/cm
```

## Windows
***Coming soon***

<br>
<br>
<h2 align="right">
    <a href="Command-Usage">
        Next <b>⇨</b>
        <br>
        Command Usage
    </a>
</h1>