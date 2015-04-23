Check Server date
yum upgrade
sed -i s/SELINUX=enforcing/SELINUX=disabled/g /etc/selinux/config
reboot
yum install make wget openssl-devel ncurses-devel newt-devel libxml2-devel kernel-devel gcc gcc-c++ sqlite-devel e2fsprogs-devel keyutils-libs-devel krb5-devel libogg libselinux-devel libsepol-devel libxml2-devel libtiff-devel gmp php-pear php-pear-DB php-gd php-mysql php-pdo kernel-devel ncurses-devel audiofile-devel libogg-devel openssl-develmysql httpdmysql-develmysql-server zlib-devel perl-DateManip sendmail-cf sox make

wget http://downloads.asterisk.org/pub/telephony/dahdi-linux-complete/dahdi-linux-complete-current.tar.gz
wget http://downloads.asterisk.org/pub/telephony/libpri/libpri-1.4-current.tar.gz
wget http://downloads.asterisk.org/pub/telephony/asterisk/asterisk-11-current.tar.gz

DAHDI: make && make install && make config
LIBPRI: make && make instal
ASTERISK: ./configure --libdir=/usr/lib64 && make menuselect && make && make install
make samples
make config
service asterisk start


Dahdi Module unload:

lsmod | grep dahdi
modprobe -r <results>

uninstall dahdi : find / | grep dahdi > results
		  xargs rm -R < results


Alternate Asterisk INSTALL:

yum install dnsmasq 
rpm -Uvh http://packages.asterisk.org/centos/6/current/x86_64/RPMS/asterisknow-version-3.0.0-1_centos6.noarch.rpm
yum update
yum install asterisk asterisk-configs --enablerepo=asterisk-11
  service asterisk start

DAHDI Configuration :

/etc/modprobe.d/dahdi.conf > options wct4xxp default_linemode=e1