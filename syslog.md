 log01

/etc/rsyslog.conf

uncomment the 4 comm lines

<img width="1605" height="1005" alt="image" src="https://github.com/user-attachments/assets/7f3ad52e-2542-411d-8249-4c3ac2b7ae88" />


web01

add

/etc/rsyslog.d/sec350.conf

<img width="584" height="143" alt="image" src="https://github.com/user-attachments/assets/c09297e6-d3ee-4b81-98d7-a2fcd30fbc95" />

to add login logs

<img width="671" height="140" alt="image" src="https://github.com/user-attachments/assets/238311a6-b8b4-43f7-8923-859ada89db5c" />



test 

```
logger -t test testmessage 
```

 log01

read log

```
tail -f /var/log/messages
```
