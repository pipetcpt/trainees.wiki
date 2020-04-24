## 오자마자 해야 할 일

1. Chocolatey (Windows) 혹은 Homebrew (macOS) 설치

**Chocolatey** https://chocolatey.org/install

```sh
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))
```

```sh
choco install git
```

**Homebrew** https://brew.sh/index_ko

```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
```

```sh
brew install git
```