## Proxy
export http_proxy="http://user:password@host:port"
export https_proxy="http://user:password@host:port"

### Dynamic socket
ssh -D 8080 name@myserver.com
export http_proxy=socks5://127.0.0.1:8080 https_proxy=socks5://127.0.0.1:8080

## Gateway
Use command
-> ip route add default via 192.168.1.254

or 

-> route add default gw {IP-ADDRESS} {INTERFACE-NAME}