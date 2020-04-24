## 오자마자 해야 할 일

- [Github](https://github.com)에 계정을 만듭니다.
- 그 후 아이디를 알려주세요. (shan@catholic.ac.kr 로 메일 혹은 shanmdphd 카톡 메세지)
- 이 저장소를 Watch / Star 해주세요.

## Chocolatey (Windows) 혹은 Homebrew (macOS) 설치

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