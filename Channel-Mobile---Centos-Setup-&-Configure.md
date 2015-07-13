**Bluetooth Library:**
 * yum -y install bluez-utils bluez-libs bluez-libs-devel bluez-hcidump automake autoconf subversion gcc gcc-c++

**Asetrisk Installation:**
 * cd /usr/src
 * wget http://downloads.asterisk.org/pub/telephony/asterisk/asterisk-11-current.tar.gz
 * yum update -y
 * sed -i s/SELINUX=enforcing/SELINUX=disabled/g /etc/selinux/config
 * reboot
 * yum install -y make wget openssl-devel ncurses-devel  newt-devel libxml2-devel kernel-devel gcc gcc-c++     sqlite-devel libuuid-devel

