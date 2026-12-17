# Introdução

Iniciamos a máquina alvo e conectei pelo openvpn.

**IP ALVO: 10.64.169.119**

Começaremos com o nmap enumerando as portas abertas como primeira task.

### Task 1: Enumerando a máquina alvo
```bash
nmap 10.64.169.119
```
=> Resultado:
| PORT | STATE | SERVICE |
| --- | --- | --- |
| 21/tcp | open | ftp |
| 22/tcp | open | ssh |
| 80/tcp | open | tcpwrapped |
| 111/tcp | open | tcpwrapped |
| 139/tcp | open | tcpwrapped |
| 143/tcp | filtered | imap |

Então descobrimos quantas portas estão abertas.

### Task 2: Enumerando Samba por compartilhamentos

Com o comando:
```bash
smbclient -L //10.64.169.119 -N
```
Conseguimos enumerar quantos compartilhamentos estão disponíveis no smb.

=> Resultado:

| Sharename | Type | Comment |
| --- | --- | --- |
| print$ | Disk | Printer Drivers |
| **anonymous** | **Disk** | |
| IPC$ | IPC | IPC Service (kenobi server (Samba, Ubuntu)) |

após entrar como anonymous, sem senha, conseguimos extrair o arquivo `log.txt`.

executando: 
```bash 
cat log.txt
```
vemos que o usuário Kenobi salvou a senha `id_rsa` no diretório `home/kenobi/.ssh/id_rsa.` (uma chave ssh).

Usando um script do nmap que a própria sala nos disponibiliza, conseguimos ver quais diretórios conseguimos montar:

```bash
nmap -p 111 --script=nfs-ls,nfs-statfs,nfs-showmount 10.64.169.119
```
=> Resultado:

```text
PORT    STATE SERVICE
111/tcp open rpcibnd
| nfs-showmount:
|_ /var * 
```
