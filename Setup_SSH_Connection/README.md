# Remote access and Control With SSH

## For Kali or Ubuntu Setup

### Install Open-Server if not installed
```
sudo apt update
sudo apt install openssh-server -y
sudo systemctl enable --now ssh
```

### Then install firewall UFW
```
Sudo apt install ufw
Sudo systemctl enable --now ufw
```
### Set rules
```
Sudo ufw allow 2222/tcp
```
- You can assign any port of your choice. Here i used port 2222

### Enable firewall rules
```
Sudo ufw enable
```
### Generate ssh key
```
ssh-keygen -t ed25519 -a 200 -C "username@description"
```
## Basic diagnoses 

### Check for existing keys
```
ls -la ~/.ssh/
```
### Check and apply file permissions on generated key 
```
ls -ld ~/.ssh
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed26619
chmod 644 ~/.ssh/*.pub
```

## NB: Make sure the files are owned by you, not root:
### Run this command 
```
chown -R $USER:$USER ~/.ssh
```
### Copy public key to server 
```
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@server
```


## For Windows Setup

### Step 1. Install OpenSSH Server on Windows Server
```
Get-WindowsCapability -Online | Where-Object Name -like 'OpenSSH.Server*'
```
### If it is not installed, run
```
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
```
### Step 2. Start the SSH service
```
Start-Service sshd
```
### Configure it to start automatically
```
Set-Service -Name sshd -StartupType Automatic
```
### Check its status
```
Get-Service sshd
```
### Step 3. Allow SSH through Windows Firewall
```
New-NetFirewallRule -Name sshd -DisplayName "OpenSSH Server" -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22
```
### NB: Here you can choose any random port that is not unversily used for security purposes

### NB: For a normal Windows user, the authorized keys file is
```
C:\Users\USERNAME\.ssh\authorized_keys
```
### If you are using an Administrator account, Windows OpenSSH normally uses
```
C:\ProgramData\ssh\administrators_authorized_keys
```

# Directory Creation

### Step 1. Create the SSH directory. For an Administrator account, run
```
New-Item -ItemType Directory -Force C:\ProgramData\ssh
```

### Step 2. Add Kali’s public key if you did not use the command in Linux SSH set above. Open the authorized keys file
```
notepad C:\ProgramData\ssh\administrators_authorized_keys
```

- Paste the public key copied from Kali
- Save the file

### Step 3. Configure file permissions
- Windows requires restrictive permissions on the administrators’ authorized keys file
- Run PowerShell as Administrator
```
icacls "C:\ProgramData\ssh\administrators_authorized_keys" /inheritance:r
```
- Then this
```
icacls "C:\ProgramData\ssh\administrators_authorized_keys" /grant "SYSTEM:F"
```
- And this
```
icacls "C:\ProgramData\ssh\administrators_authorized_keys" /grant "Administrators:F"
```
- These permissions restrict access to SYSTEM and Administrators

### Step 4. Restart SSH
- Restart-Service sshd
- You can as well copy ssh key direct from remote computer with this command
```
ssh-copy-id -i ~/.ssh/id_ed25519.pub -p 22 username@Ip
```

# Bonus
### Transfering files
- Transfer files from Kali to Windows Server
```
scp report.txt windows_username@192.168.56.20:C:/Users/windows_username/Documents/
```

- You can also transfer an entire directory
```
scp -r myfolder windows_username@192.168.56.20:C:/Users/windows_username/Documents/
```

### Troubleshooting
- Check the SSH port on Windows Server
```
Get-NetTCPConnection -State Listen | Where-Object LocalPort -in 22,2222
```

- Check the SSH configuration
```
notepad C:\ProgramData\ssh\sshd_config
```

- Check Windows Firewall
```
Get-NetFirewallRule -Name sshd
```
- If you are using port 22, create a firewall rule restricted to your VirtualBox network
```
New-NetFirewallRule -Name "OpenSSH-22" -DisplayName "OpenSSH Port 22" -Direction Inbound -Protocol TCP -LocalPort 22 -RemoteAddress 192.168.56.0/24 -Action Allow
```

- Test Running Port
```
nc -zv WINDOWS_SERVER_IP 22
```
