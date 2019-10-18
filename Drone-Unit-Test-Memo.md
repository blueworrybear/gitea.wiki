https://github.com/drone/drone-cli/releases/download/v1.1.0/drone_darwin_amd64.tar.gz
https://github.com/drone/drone-cli/releases/download/v1.1.0/drone_darwin_amd64.tar.gz

cd /home
git clone https://github.com/blueworrybear/gitea.git
cd gitea
git checkout attachment-edit
curl -L https://github.com/drone/drone-cli/releases/download/v1.1.0/drone_linux_amd64.tar.gz | tar zx
sudo cp drone /usr/local/bin
drone exec --event pull_request 