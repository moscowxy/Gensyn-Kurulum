Sudo Komutu Yükle
apt update
apt install sudo
1. Sistem Paketlerini Güncelle
sudo apt update && sudo apt upgrade -y

2. Bağımlılıkları yükle
sudo apt install screen curl iptables build-essential git wget lz4 jq make gcc nano automake autoconf tmux htop nvme-cli libgbm1 pkg-config libssl-dev libleveldb-dev tar clang bsdmainutils ncdu unzip libleveldb-dev  -y

3. Python Kur
sudo apt install python3 python3-pip python3-venv python3-dev -y

4. nodeyi kur 
sudo apt update
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo bash -
sudo apt install -y nodejs
node -v
npm install -g yarn
yarn -v

5. Yarn Kur
curl -o- -L https://yarnpkg.com/install.sh | bash

export PATH="$HOME/.yarn/bin:$HOME/.config/yarn/global/node_modules/.bin:$PATH"

source ~/.bashrc

6. Repoyı Klonla

git clone https://github.com/gensyn-ai/rl-swarm/

1- Yeni Bir Screen Oluştur
screen -S swarm

2- Klasöre Git
cd rl-swarm

3- Swarm’ı Başlat
python3 -m venv .venv
source .venv/bin/activate

./run_rl_swarm.sh
