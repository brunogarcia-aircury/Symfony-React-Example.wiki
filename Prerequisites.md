To install nodejs and yarn I followed this guide ([How to Install Node.js on Ubuntu 20.40](https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-20-04)).

Following the instructions <i>Option 2 — Installing Node.js with Apt Using a NodeSource PPA</i>
Run:
```
cd ~
curl -sL https://deb.nodesource.com/setup_16.x -o /tmp/nodesource_setup.sh
```
```
sudo bash /tmp/nodesource_setup.sh
```
More info in the guide.
Then install node.js 16.x with:
```
sudo apt-get install -y nodejs
```
I install some development tools running:
```
sudo apt-get install gcc g++ make
```
To install Yarn package manager, run:
```
curl -sL https://dl.yarnpkg.com/debian/pubkey.gpg | gpg --dearmor | sudo tee /usr/share/keyrings/yarnkey.gpg >/dev/null
sudo apt-get update
sudo apt-get install yarn
```

