# protonmulian
Another short guide on how to install docker on a raspberrypi 4, running amule on it and protect with protonvpn. 


Take this guide as a list of notes and not a comprehensive guide; maybe we we'll reach this form but not now.

HW: Raspberry Pi 4 Model B Rev 1.1 - 4GB 
OS: Raspbian GNU/Linux 13 (trixie) 
KERNEL: Linux raspberrypi 6.18.70-v8+

# Install Docker Engine on Debian (root user)
Reference: https://docs.docker.com/engine/install/debian/

Remove conflicting packages: 
```
sudo apt remove $(dpkg --get-selections docker.io docker-compose docker-doc docker-buildx podman-docker containerd runc | cut -f1)
```
Add docker repository: 
```
# Add Docker's official GPG key:
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl start docker
```
Verify the installation: 
```
sudo docker run hello-world
```
If any error were thrown, use this script instead: 
```
 curl -fsSL https://get.docker.com -o get-docker.sh
 sudo sh get-docker.sh
```
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
