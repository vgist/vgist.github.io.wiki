```
#! /bin/sh
#

echo "Let's begin..."
echo "Update System"
yum clean all
yum update -y
yum install sudo -y

# Timezone
timedatectl set-timezone Asia/Shanghai
timedatectl set-local-rtc 0
timedatectl

# tmpfs
systemctl start tmp.mount
systemctl enable tmp.mount

# journal
journalctl --vacuum-time=1d
journalctl --vacuum-size=100M

# Clean aegis quartz aliservice
echo "Clean aegis quartz aliservice"
curl -sSL http://update.aegis.aliyun.com/download/quartz_uninstall.sh -o quartz_uninstall.sh && chmod +x quartz_uninstall.sh | bash
curl -sSL http://update.aegis.aliyun.com/download/uninstall.sh -o uninstall.sh && chmod +x uninstall.sh | bash
systemctl disable aliyun accounts-daemon aliyun-util cloud-init-upgrade cloud-init cloud-init-local cloud-final cloud-config
systemctl stop aliyun accounts-daemon aliyun-util cloud-init-upgrade cloud-init cloud-init-local cloud-final cloud-config
rm -rf /etc/systemd/system/aliyun-util.service
rm -rf /etc/init.d/agentwatch
rm -rf /etc/aliyun-util
rm -rf /usr/sbin/aliyun*
rm -rf /usr/local/aegis
rm -rf /usr/local/aegis*
rm -rf /usr/local/share/aliyun*
rm -rf /lib/systemd/system/aliyun.service
rm -rf /lib/systemd/system/accounts-daemon.service
rm -rf /lib/systemd/system/cloud-final*

# Clear aliyun welcome
echo "clear aliyun welcome"
[[ -f /etc/motd ]] && mv /etc/motd /etc/motd.1
```