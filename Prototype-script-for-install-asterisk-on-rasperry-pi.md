sudo su- root
apt-get install build-essential  
apt-get install openssl libxml2-dev libncurses5-dev uuid-dev sqlite3 libsqlite3-dev pkg-config libjansson-dev

cd /usr/src
wget http://downloads.asterisk.org/pub/telephony/asterisk/asterisk-13-current.tar.gz 
tar xvf asterisk-13-current.tar.gz
cd asterisk-13*/ 
./configure
make menuselect 
make clean && make distclean *./configure --disable-asteriskssl --libdir=/usr/lib64 --with-bluetooth 
apt-get install bluetooth bluez
sudo apt-get install libbluetooth-dev
make 
make install
make samples 


