\# First Login



Logged into Ubuntu Server.



Verified:



\- Ubuntu Version

\- Kernel

\- Memory

\- Disk Space

\- IP Address



Commands Used



lsb\_release -a



uname -r



hostname -I



free -h



df -h



\## Swap Configuration



Created an 8 GB swap file.



Commands



sudo fallocate -l 8G /swapfile



sudo chmod 600 /swapfile



sudo mkswap /swapfile



sudo swapon /swapfile



echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab



\## Result



Swap successfully configured.

