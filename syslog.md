 log01

/etc/rsyslog.conf

uncomment the 4 comm lines

<img width="1605" height="1005" alt="image" src="https://github.com/user-attachments/assets/7f3ad52e-2542-411d-8249-4c3ac2b7ae88" />

or add a drop in .conf file in /etc/rsyslog.d/

<img width="1384" height="417" alt="image" src="https://github.com/user-attachments/assets/c9c7410c-cde8-424e-8a4a-9e0caf2f0f88" />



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

fw01

<img width="1227" height="56" alt="image" src="https://github.com/user-attachments/assets/6b6adad3-5def-4cf2-9714-964477b7fba2" />

I had to use host instead of remote