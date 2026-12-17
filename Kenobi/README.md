# Introdução

Iniciamos a máquina alvo e conectei pelo openvpn.

IP ALVO: 10.64.169.119

começaremos com o nmap enumerando as portas abertas como primeira task.

### task 1: Enumerando a máquina alvo
```bash
nmap 10.64.169.119
```
então descobrimos quantas portas estão abertas.

### task 2: Enumerando Samba por compartilhamentos

com o comando:
```bash
smbclient -L //10.64.169.119 -N
```
conseguimos enumerar quantos compartilhamentos estão disponíveis no smb.

