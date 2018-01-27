Welcome to the ssh- wiki!

在pi上安装openvpn
# sudo openvpn /etc/openvpn/innospace.ovpn

ssh -N -f -R 2222:127.0.0.1:22 like@10.0.0.115

ssh -CqTfnN -o TCPKeepAlive=yes -o ServerAliveInterval=60 -R 2222:127.0.0.1:22 like@10.0.0.115

ServerAliveInterval 60

在115上
ssh -p 2222 pi@localhost
延伸
http://bencane.com/2017/04/15/using-stunnel-and-tinyproxy-to-hide-http-traffic/