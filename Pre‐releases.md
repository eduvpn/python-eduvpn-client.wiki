# Installation

Sometimes we might ask you to test a development/pre-release release. This is the instruction on how to get this pre-release.


### Debian 11

``` console
$ sudo apt update
$ sudo apt install apt-transport-https wget
$ wget -O- https://app.eduvpn.org/linux/v4-dev/deb/app+linux+dev@eduvpn.org.asc | gpg --dearmor | sudo tee /usr/share/keyrings/eduvpn-v4-dev.gpg >/dev/null
$ echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/eduvpn-v4-dev.gpg] https://app.eduvpn.org/linux/v4-dev/deb/ bullseye main" | sudo tee /etc/apt/sources.list.d/eduvpn-v4-dev.list
$ sudo apt update
$ sudo apt install eduvpn-client
$ sudo apt upgrade
```

### Debian 12

``` console
$ sudo apt update
$ sudo apt install apt-transport-https wget
$ wget -O- https://app.eduvpn.org/linux/v4-dev/deb/app+linux+dev@eduvpn.org.asc | gpg --dearmor | sudo tee /usr/share/keyrings/eduvpn-v4-dev.gpg >/dev/null
$ echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/eduvpn-v4-dev.gpg] https://app.eduvpn.org/linux/v4-dev/deb/ bookworm main" | sudo tee /etc/apt/sources.list.d/eduvpn-v4-dev.list
$ sudo apt update
$ sudo apt install eduvpn-client
$ sudo apt upgrade
```

### Ubuntu 20.04

``` console
$ sudo apt update
$ sudo apt install apt-transport-https wget
$ wget -O- https://app.eduvpn.org/linux/v4-dev/deb/app+linux+dev@eduvpn.org.asc | gpg --dearmor | sudo tee /usr/share/keyrings/eduvpn-v4-dev.gpg >/dev/null
$ echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/eduvpn-v4-dev.gpg] https://app.eduvpn.org/linux/v4-dev/deb/ focal main" | sudo tee /etc/apt/sources.list.d/eduvpn-v4-dev.list
$ sudo apt update
$ sudo apt install eduvpn-client
$ sudo apt upgrade
```

### Ubuntu 22.04

``` console
$ sudo apt update
$ sudo apt install apt-transport-https wget
$ wget -O- https://app.eduvpn.org/linux/v4-dev/deb/app+linux+dev@eduvpn.org.asc | gpg --dearmor | sudo tee /usr/share/keyrings/eduvpn-v4-dev.gpg >/dev/null
$ echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/eduvpn-v4-dev.gpg] https://app.eduvpn.org/linux/v4-dev/deb/ jammy main" | sudo tee /etc/apt/sources.list.d/eduvpn-v4-dev.list
$ sudo apt update
$ sudo apt install eduvpn-client
$ sudo apt upgrade
```

### Ubuntu 23.04

``` console
$ sudo apt update
$ sudo apt install apt-transport-https wget
$ wget -O- https://app.eduvpn.org/linux/v4-dev/deb/app+linux+dev@eduvpn.org.asc | gpg --dearmor | sudo tee /usr/share/keyrings/eduvpn-v4-dev.gpg >/dev/null
$ echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/eduvpn-v4-dev.gpg] https://app.eduvpn.org/linux/v4-dev/deb/ lunar main" | sudo tee /etc/apt/sources.list.d/eduvpn-v4-dev.list
$ sudo apt update
$ sudo apt install eduvpn-client
$ sudo apt upgrade
```

### Ubuntu 23.10

``` console
$ sudo apt update
$ sudo apt install apt-transport-https wget
$ wget -O- https://app.eduvpn.org/linux/v4-dev/deb/app+linux+dev@eduvpn.org.asc | gpg --dearmor | sudo tee /usr/share/keyrings/eduvpn-v4-dev.gpg >/dev/null
$ echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/eduvpn-v4-dev.gpg] https://app.eduvpn.org/linux/v4-dev/deb/ mantic main" | sudo tee /etc/apt/sources.list.d/eduvpn-v4-dev.list
$ sudo apt update
$ sudo apt install eduvpn-client
$ sudo apt upgrade
```

### Linux Mint 20.x

``` console
$ sudo apt update
$ sudo apt install apt-transport-https wget
$ wget -O- https://app.eduvpn.org/linux/v4-dev/deb/app+linux+dev@eduvpn.org.asc | gpg --dearmor | sudo tee /usr/share/keyrings/eduvpn-v4-dev.gpg >/dev/null
$ echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/eduvpn-v4-dev.gpg] https://app.eduvpn.org/linux/v4-dev/deb/ focal main" | sudo tee /etc/apt/sources.list.d/eduvpn-v4-dev.list
$ sudo apt update
$ sudo apt install eduvpn-client
$ sudo apt upgrade
```

### Linux Mint 21.x

``` console
$ sudo apt update
$ sudo apt install apt-transport-https wget
$ wget -O- https://app.eduvpn.org/linux/v4-dev/deb/app+linux+dev@eduvpn.org.asc | gpg --dearmor | sudo tee /usr/share/keyrings/eduvpn-v4-dev.gpg >/dev/null
$ echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/eduvpn-v4-dev.gpg] https://app.eduvpn.org/linux/v4-dev/deb/ jammy main" | sudo tee /etc/apt/sources.list.d/eduvpn-v4-dev.list
$ sudo apt update
$ sudo apt install eduvpn-client
$ sudo apt upgrade
```

### Fedora (37 & 38 & 39)

``` console
$ curl -O https://app.eduvpn.org/linux/v4-dev/rpm/app+linux@eduvpn.org.asc
$ sudo rpm --import app+linux+dev@eduvpn.org.asc
$ cat << 'EOF' | sudo tee /etc/yum.repos.d/python-eduvpn-client_v4-dev.repo
[python-eduvpn-client_v4-dev]
name=eduVPN for Linux 4.x Pre-releases (Fedora $releasever)
baseurl=https://app.eduvpn.org/linux/v4-dev/rpm/fedora-$releasever-$basearch
gpgcheck=1
EOF
$ sudo dnf install eduvpn-client
$ sudo dnf upgrade
```

### CentOS (Stream 9)

``` console
$ curl -O https://app.eduvpn.org/linux/v4-dev/rpm/app+linux@eduvpn.org.asc
$ sudo rpm --import app+linux+dev@eduvpn.org.asc
$ cat << 'EOF' | sudo tee /etc/yum.repos.d/python-eduvpn-client_v4-dev.repo
[python-eduvpn-client_v4-dev]
name=eduVPN for Linux 4.x Pre-releases (CentOS Stream 9)
baseurl=https://app.eduvpn.org/linux/v4-dev/rpm/centos-stream+epel-next-9-$basearch
gpgcheck=1
EOF
$ sudo dnf install eduvpn-client
$ sudo dnf upgrade
```
