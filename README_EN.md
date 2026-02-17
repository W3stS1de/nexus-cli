# Nexus CLI - Node Installation Guide

**English** | [Русский](README.md)


**VPS Configuration:** DE-R9-16
- 8 vCPU (Ryzen 9 5950x)
- 16 GB RAM
- 240 GB NVMe
- Ubuntu 22.04 LTS



## 1. Server Preparation

### 1.1 Connect to VPS
```bash
ssh root@YOUR_VPS_IP
```



### 1.2 Install Dependencies
```bash
sudo apt update
```
```bash
sudo apt upgrade -y
```
```bash
sudo apt install -y curl git htop nano screen
```




## 2. Installing Rust




### 2.1 Download and Install
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

> **Select option:** 1 (default installation)



### 2.2 Activate Environment
```bash
source $HOME/.cargo/env
```



### 2.3 Verify Installation
```bash
rustc --version
```
```bash
cargo --version
```

---



## 3. Installing Nexus CLI



### 3.1 Automatic Installation
```bash
curl https://cli.nexus.xyz/ | sh
```


> **When prompted for Terms of Use, type:** yes



### 3.2 Check Version
```bash
nexus-cli --version
```

---


## 4. Registration and Setup



### 4.1 Register Wallet
```bash
nexus-cli register-user --wallet-address 0xYOUR_WALLET_ADDRESS
```

> ⚠️ **Replace** `0xYOUR_WALLET_ADDRESS` with your actual address



### 4.2 Register Node


```bash
nexus-cli register-node --node-id YOUR_NODE_ID
```

> ⚠️ **Replace** `YOUR_NODE_ID` with your Node ID from https://app.nexus.xyz



### 4.3 Verify Configuration


```bash
cat ~/.nexus/config.json
```

---



## 5. SWAP Configuration



### 5.1 Create 48GB SWAP File


```bash
sudo fallocate -l 48G /swapfile
```

```bash
sudo chmod 600 /swapfile
```

```bash
sudo mkswap /swapfile
```


```bash
sudo swapon /swapfile
```



### 5.2 Verify SWAP


```bash
free -h
```



### 5.3 Make SWAP Permanent


```bash
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```



### 5.4 Optimize SWAP


```bash
sudo sysctl vm.swappiness=10
```


```bash
echo 'vm.swappiness=10' | sudo tee -a /etc/sysctl.conf
```

---



## 6. Starting the Node


### 6.1 Create Screen Session


```bash
screen -S nexus
```


### 6.2 Start Node Inside Screen


```bash
nexus-cli start --max-difficulty extra_large
```


### 6.3 Detach from Screen

> Node will continue running in background

Press: `Ctrl+A` then `D`


### 6.4 Reattach to Screen


```bash
screen -r nexus
```


### 6.5 List All Screen Sessions


```bash
screen -ls
```


### 6.6 Stop Node


```bash
# Attach to screen
screen -r nexus

# Stop node (Ctrl+C)
# Exit screen
exit
```

---


## 7. Monitoring



### 7.1 Resource Monitoring

Interactive monitoring:

```bash
htop
```

> Exit: `F10`


### 7.2 Check Memory


```bash
free -h
```


### 7.3 Disk Usage


```bash
df -h
```


### 7.4 Nexus Processes


```bash
ps aux | grep nexus
```

### 7.5 View Logs


Attach to screen session:

```bash
screen -r nexus
```

Or view log file:

```bash
tail -f ~/.nexus/logs/nexus-cli.log
```

---


Stop current node:

```bash
screen -r nexus
# Press Ctrl+C
```

Detach from screen: `Ctrl+A` then `D`

---


## Quick Commands

### Attach to Node

```bash
screen -r nexus
```

### View Logs

```bash
tail -f ~/.nexus/logs/nexus-cli.log
```

### Check Resources
```bash
htop
```

### Check Memory

```bash
free -h
```

### List Screen Sessions


```bash
screen -ls
```

---

## Final Launch Command

**Create screen and start node:**

```bash
screen -S nexus
nexus-cli start --max-difficulty extra_large
```

**Detach from screen:** `Ctrl+A` then `D`

**Reattach:**
```bash
screen -r nexus
```
