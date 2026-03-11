<img width="1822" height="1018" alt="image" src="https://github.com/user-attachments/assets/6e32a330-3c31-44b7-9fb6-20adc405b9e2" />

go to ~/.ssh

make a keypair

```
ssh-keygen
```

copy the key

```
ssh-copy-id -i ~/.ssh/id_rsa.pub [username]@[server-ip-address]
```

add user

```
sudo useradd <username>
```
add password

```
sudo passwd <username>
passwd
```

to make the user password less

```
sudo passwd -d <username>
passwd -d
```