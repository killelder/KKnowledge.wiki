[Python3]  
  
# Basic  
使用socket可以快速拼湊出TCP與UDP用戶端和伺服器  
  
### TCP : 可靠性連線  
### UCP : 非可靠性連線  
[TCP與UDP介紹](http://www.pcnet.idv.tw/pcnet/network/network_ip_tcp.htm)  
  
因為UDP不需要保證傳輸的資料正確性, 所以UDP可以攜帶更多的資料, 可以傳輸更多  
  
## TCP Client  
在滲透測試的時候, 通常需要很快地做出一個TCP client來測試, 傳送垃圾資料, 做模糊測試  
以下是一段簡單的TCP client  
```python
import socket
target_host = "www.google.com"
target_port = 80

#建立socket物件, #1
client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
#讓clinet連線, #2
client.connect((target_host,target_port))
#傳送一些資料, #3 (這邊python2跟3不一樣, 因為3這邊要改成bit encoding)
client.send(b"GET / HTTP/1.1\r\nHost: google.com\r\n\r\n")
#接收一些資料, #4
response = client.recv(4096)

print(response)
```
1. AF_INET表示使用一個標準IPv4位址或主機名稱, SOCK_STREAM代表這會是個TCP client  
2. 把client連上伺服器  
3. 傳送一些資料  
4. 接收一些資料回來  
上面的程式有三個假設: 1. 一定會連線成功 2. 伺服器一定會等我們送資料過去 3. 伺服器一定會在短時間回傳資料  
  
**但目前執行上述程式, 出現回復HTTP 301 Status**  
改target_host = "http://www.google.com"  
會出現  
> [Errno 11001] getaddrinfo failed  
  
這代表target_host name有問題  
後來發現是書上範例有問題, Host那邊少了www要改成  
> client.send(b"GET / HTTP/1.1\r\nHost: www.google.com\r\n\r\n")  
  
所以正確的會是
```python
import socket
target_host = "www.google.com"
target_port = 80

#建立socket物件, #1
client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
#讓clinet連線, #2
client.connect((target_host,target_port))
#傳送一些資料, #3 (這邊python2跟3不一樣, 因為3這邊要改成bit encoding)
client.send(b"GET / HTTP/1.1\r\nHost: www.google.com\r\n\r\n")
#接收一些資料, #4
response = client.recv(4096)

print(response)
```
如果連接成功應該會看到  
```python
b'HTTP/1.1 200 OK\r\nDate: Sun, 30 Sep 2018 17:33:20 GMT\r\nExpires: -1\r\nCache-Control: private, max-age=0\r\nContent-Type: text/html; charset=ISO-8859-1\r\nP3P: CP="This is not a P3P policy! See g.co/p3phelp for more info."\r\nServer: gws\r\nX-XSS-Protection: 1; mode=block\r\nX-Frame-Options: SAMEORIGIN\r\nSet-Cookie: 1P_JAR=2018-09-30-17; expires=Tue, 30-Oct-2018 17:33:20 GMT; path=/; domain=.google.com\r\nSet-Cookie:......
```

```python
import socket
target_host = "127.0.0.1"
target_port = 80

#建立socket, #1
client = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
#傳送一些資料, #2
client.sendto(b"AABBCC",(target_host,target_port))
#接收一些資料, #3
data, addr = client.recvfrom(4096)
print(data)
```
**現在這個執行會跳出  [WinError 10054] 遠端主機已強制關閉一個現存的連線。**  
這表示我們被踢掉了  
但因為連一個byte都receive不了, 所以不太可能是因為攻擊到網站而被擋  
有可能需要加上headers, **但是socket還不知道怎麼加header**  
  
##換掉NetCat  
NetCat是一個網路後門, 讓遠端連線的電腦可以在滲透的電腦上面做cmdline的動作  
所以一般具有安全性的電腦都不會安裝這個東西, 但可能還是會安裝python(尤其linux)  
所以這種情形下, 利用python也可以達成NetCat的功用  
  


