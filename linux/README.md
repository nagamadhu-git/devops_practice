# Linux Commands

## File & Directory (Daily)
pwd
ls
ls -l
cd
mkdir
rm
rm -rf
cp
mv
touch

## File Viewing & Logs (Very Important)
cat
less
head
tail
tail -f

## Permissions
ls -l
chmod
chown

## Process Management
ps -ef
top
kill

## Disk & Memory
df -h
du -sh
free -m

## Search & Debugging
grep
find

## Networking
ip a
ss -tulnp
ping
curl

## Redirection & Pipes
>
>>
|

## SSH & Remote Access
ssh
scp

## Services & Logs
systemctl status
systemctl restart
journalctl

## awk (Important for DevOps)
awk '{print $1}' file
awk '{print $1,$2}' file
awk -F ":" '{print $1}' /etc/passwd
awk '$3 > 1000 {print $1}' /etc/passwd

df -h | awk '{print $1,$5}'
ps -ef | awk '{print $2,$8}'
free -m | awk 'NR==2 {print $4}'

