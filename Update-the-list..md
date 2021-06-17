```
apt-get update && apt-get upgrade -y && apt-get dist-upgrade -y && apt-get install build-essential unattended-upgrades apt-listchanges -y && dpkg-reconfigure unattended-upgrades && apt-get clean -y && apt-get autoremove -y && apt-get autoclean -y && apt-get install -f -y
add-apt-repository ppa:longsleep/golang-backports
apt-get update && apt-get install gpg git golang-go screen -y
git clone --depth 1 https://github.com/complexorganizations/unbound-manager
cd unbound-manager && go build .
# screen -S unbound_background_service
# ./unbound-manager -validation=false
```