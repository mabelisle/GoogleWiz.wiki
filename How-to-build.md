# Instructions to build the ZIP file

## Pre-requirements
``
apt install simg2img git git-lfs liblz4-tool xmlstarlet zip
``
## Configuration
``
git lfs install
``
## Clone the Repositories
``
git clone https://github.com/mabelisle/GoogleWiz.git
git clone https://gitlab.com/mabelisle/googlewiz-apps.git
``
## Load the /system image
``
simg2img ~/system.img ~/oreo.img && \
sudo mount -o loop oreo.img googlewiz/system && \
sudo chown -R mabelisle:mabelisle ~/googlewiz/system && \
cd googlewiz/
``
## Execute the script
``
./makeoreorom.sh
``
## Create the ZIP file
``
zip -r ~/googlewiz_oreo_vXX.zip . -x *.git* androidfiles/\* makeoreorom.sh README.md img/\* .gitignore .gitattributes
``
## Unmount the /system image
``
sudo umount ~/googlewiz/system && cd ~/ && rm ~/oreo.img
``