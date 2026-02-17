# Nexus CLI - Руководство по установке ноды

[English](README_EN.md) | **Русский**


**Конфигурация VPS:** DE-R9-16
- 8 vCPU (Ryzen 9 5950x)
- 16 GB RAM
- 240 GB NVMe
- Ubuntu 22.04 LTS



## 1. Подготовка сервера

### 1.1 Подключение к VPS
```bash
ssh root@YOUR_VPS_IP
```

### 1.2 установка зависимостей
```bash
sudo apt update
```
```bash
sudo apt upgrade -y
```
```bash
sudo apt install -y curl git htop nano screen
```


## 2. Установка Rust

### 2.1 Скачивание и установка
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

> **Выберите вариант:** 1 (default installation)

### 2.2 Активация окружения
```bash
source $HOME/.cargo/env
```

### 2.3 Проверка установки
```bash
rustc --version
```
```bash
cargo --version
```

---

## 3. Установка Nexus CLI

### 3.1 Автоматическая установка
```bash
curl https://cli.nexus.xyz/ | sh
```

> **При запросе Terms of Use введите:** yes

### 3.2 Проверка версии
```bash
nexus-cli --version
```

---

## 4. Регистрация и настройка

### 4.1 Регистрация кошелька
```bash
nexus-cli register-user --wallet-address 0xВАШ_АДРЕС_КОШЕЛЬКА
```

> ⚠️ **Замените** `0xВАШ_АДРЕС_КОШЕЛЬКА` на ваш реальный адрес

### 4.2 Регистрация ноды
```bash
nexus-cli register-node --node-id ВАШ_NODE_ID
```

> ⚠️ **Замените** `ВАШ_NODE_ID` на ваш Node ID с https://app.nexus.xyz

### 4.3 Проверка конфигурации
```bash
cat ~/.nexus/config.json
```

---

## 5. Настройка SWAP

### 5.1 Создание SWAP файла 48GB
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

### 5.2 Проверка SWAP
```bash
free -h
```

### 5.3 Автозагрузка SWAP
```bash
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

### 5.4 Оптимизация SWAP
```bash
sudo sysctl vm.swappiness=10
```
```bash
echo 'vm.swappiness=10' | sudo tee -a /etc/sysctl.conf
```

---

## 6. Запуск ноды

### 6.1 Создание Screen сессии
```bash
screen -S nexus
```

### 6.2 Запуск ноды внутри Screen
```bash
nexus-cli start --max-difficulty extra_large
```

### 6.3 Отключение от Screen

> Нода продолжит работать в фоне

Нажмите: `Ctrl+A` затем `D`

### 6.4 Подключение обратно к Screen
```bash
screen -r nexus
```

### 6.5 Просмотр всех Screen сессий
```bash
screen -ls
```

### 6.6 Остановка ноды
```bash
# Подключаемся к screen
screen -r nexus

# Останавливаем ноду (Ctrl+C)
# Выходим из screen
exit
```

---

## 7. Мониторинг

### 7.1 Мониторинг ресурсов

Интерактивный мониторинг:
```bash
htop
```

> Выход: `F10`

### 7.2 Проверка памяти
```bash
free -h
```

### 7.3 Использование диска
```bash
df -h
```

### 7.4 Процессы Nexus
```bash
ps aux | grep nexus
```

### 7.5 Просмотр логов

Подключитесь к screen сессии:
```bash
screen -r nexus
```

Или просмотр файла логов:
```bash
tail -f ~/.nexus/logs/nexus-cli.log
```

---


Остановите текущую ноду:
```bash
screen -r nexus
# Нажмите Ctrl+C
```

Отключитесь от screen: `Ctrl+A` затем `D`

---


##  Быстрые команды

### Подключение к ноде
```bash
screen -r nexus
```

### Просмотр логов
```bash
tail -f ~/.nexus/logs/nexus-cli.log
```

### Проверка ресурсов
```bash
htop
```

### Проверка памяти
```bash
free -h
```

### Просмотр Screen сессий
```bash
screen -ls
```

---

##  Итоговая команда запуска

**Создание screen и запуск ноды:**
```bash
screen -S nexus
nexus-cli start --max-difficulty extra_large
```

**Отключение от screen:** `Ctrl+A` затем `D`

**Подключение обратно:**
```bash
screen -r nexus
```
