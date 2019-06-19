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
### Download any region from:
[https://www.sammobile.com/firmwares/galaxy-s8/SM-G950F](https://www.sammobile.com/firmwares/galaxy-s8/SM-G950F)
```
Extract AP_G950FXX..tar.md5
Extract system.img.lz4 and copy system.img to ~/ and rename system-pie.img
```

## Load the /system image
```
mkdir ~/GoogleWiz/system
simg2img ~/system-pie.img ~/pie.img && \
sleep 1 && \
sudo mount -o loop pie.img ~/GoogleWiz/system && \
sudo chown -R mabelisle:mabelisle ~/GoogleWiz/system && \
cd ~/GoogleWiz/
```
## Execute the script
```
./makerom.sh
```
## Create the ZIP file
```
zip -ry ~/googlewiz_pie_vXX.zip . -x *.git* additions/\* addons/\* makeoreorom.sh README.md img/\* .gitignore .gitattributes
```
## Unmount the /system image
```
sudo umount ~/GoogleWiz/system && cd ~/ && rm ~/pie.img
```