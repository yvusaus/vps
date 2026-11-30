更新及安装组件
```
apt update && apt install -y curl wget
```
一键启用BBR
```
echo "net.core.default_qdisc=fq" > /etc/sysctl.d/99-bbr.conf && \
echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.d/99-bbr.conf && \
sysctl --system
```
Sing-box-yg精装桶
```
bash <(wget -qO- https://raw.githubusercontent.com/yonggekkk/sing-box-yg/main/sb.sh)
```
重启
```
reboot
```
s5一键脚本
```
bash <(curl -fsSL https://raw.githubusercontent.com/Xjajwjjsjs/socks5-setup/main/install.sh)
```
查看
```
socks5 info
```
realm转发面板
```
curl -L https://host.wxgwxha.eu.org/https://github.com/wcwq98/realm/releases/download/v2.1/realm.sh -o realm.sh && chmod +x realm.sh &&  ./realm.sh
```
```
nano /root/realm/web/config.toml
```

一键更改roo密码
```
wget -N https://gitlab.com/rwkgyg/vpsroot/raw/main/root.sh && bash root.sh
```
