## Ubuntu 16.04/18.04
```bash
sudo apt-get install git build-essential cmake libuv1-dev libmicrohttpd-dev
git clone https://github.com/xmrig/xmrig-amd.git
cd xmrig-amd
mkdir build
cd build
cmake ..
make
```