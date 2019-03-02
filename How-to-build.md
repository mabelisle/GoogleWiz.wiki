# Instructions to build the ZIP file

## Pre-requirements
```
apt install simg2img git git-lfs liblz4-tool xmlstarlet zip
```
## Configuration
```
git lfs install
```
## Clone the Repositories
```
git clone https://github.com/mabelisle/GoogleWiz.git
git clone https://gitlab.com/mabelisle/GoogleWiz-Apps.git
```
## Get a system.img file in the home directory ~/
```
TO-DO
```
## Load the /system image
```
mkdir ~/GoogleWiz/system
simg2img ~/system.img ~/oreo.img && \
sudo mount -o loop oreo.img ~/GoogleWiz/system && \
sudo chown -R mabelisle:mabelisle ~/GoogleWiz/system && \
cd ~/GoogleWiz/
```
## Execute the script
```
./makeoreorom.sh
```
## Create the ZIP file
```
zip -r ~/googlewiz_oreo_vXX.zip . -x *.git* androidfiles/\* makeoreorom.sh README.md img/\* .gitignore .gitattributes
```
## Unmount the /system image
```
sudo umount ~/GoogleWiz/system && cd ~/ && rm ~/oreo.img
```