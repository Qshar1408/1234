Отлично! Вот пошаговая инструкция для развертывания Redis Cluster в Yandex Cloud.

### Предварительные требования
- Аккаунт в Yandex Cloud
- Установленный YC CLI (или используем Cloud Shell)
- Облачная сеть с подсетями

---

## Последовательность действий

### 1. Создаем 3 виртуальные машины

```bash
# Создаем ВМ в разных зонах доступности
yc compute instance create \
  --name redis-vm1 \
  --zone ru-central1-a \
  --cores 2 \
  --memory 4 \
  --network-interface subnet-name=default-ru-central1-a,nat-ip-version=ipv4 \
  --create-boot-disk type=network-ssd,size=20

yc compute instance create \
  --name redis-vm2 \
  --zone ru-central1-b \
  --network-interface subnet-name=default-ru-central1-b,nat-ip-version=ipv4 \
  --create-boot-disk type=network-ssd,size=20

yc compute instance create \
  --name redis-vm3 \
  --zone ru-central1-c \
  --network-interface subnet-name=default-ru-central1-c,nat-ip-version=ipv4 \
  --create-boot-disk type=network-ssd,size=20
```

### 2. Настраиваем безопасность

```bash
# Создаем группу безопасности для Redis
yc vpc security-group create \
  --name redis-cluster-sg \
  --rule "direction=ingress,port=6379,protocol=tcp" \
  --rule "direction=ingress,port=16379,protocol=tcp" \
  --rule "direction=ingress,port=22,protocol=tcp"
```

### 3. Подключаемся к каждой ВМ и устанавливаем Redis

**Для каждой ВМ выполняем:**

```bash
# Подключаемся к VM1 (замените внешний IP)
ssh yc-user@<внешний-ip-vm1>

# Обновляем систему
sudo apt update && sudo apt upgrade -y

# Устанавливаем Redis
sudo apt install redis-server -y

# Останавливаем Redis для настройки
sudo systemctl stop redis-server
```

### 4. Настраиваем Redis на каждой ВМ

Создаем конфигурационный файл `/etc/redis/redis-cluster.conf`:

```bash
sudo nano /etc/redis/redis-cluster.conf
```

**Содержимое файла:**
```conf
port 6379
cluster-enabled yes
cluster-config-file nodes.conf
cluster-node-timeout 5000
appendonly yes
bind 0.0.0.0
protected-mode no
dir /var/lib/redis
```

### 5. Запускаем Redis в режиме кластера

```bash
# Запускаем Redis с новым конфигом
sudo redis-server /etc/redis/redis-cluster.conf

# Или запускаем в screen/tmux для работы в фоне
sudo apt install screen -y
screen -S redis
sudo redis-server /etc/redis/redis-cluster.conf
# Ctrl+A, D для выхода из screen
```

### 6. Собираем кластер

**На любой из ВМ выполняем:**

```bash
# Получаем внутренние IP адреса всех ВМ
# VM1 внутренний IP
VM1_IP=$(yc compute instance get redis-vm1 --format json | jq -r '.network_interfaces[0].primary_v4_address.address')

# VM2 внутренний IP  
VM2_IP=$(yc compute instance get redis-vm2 --format json | jq -r '.network_interfaces[0].primary_v4_address.address')

# VM3 внутренний IP
VM3_IP=$(yc compute instance get redis-vm3 --format json | jq -r '.network_interfaces[0].primary_v4_address.address')

# Создаем кластер
redis-cli --cluster create \
  ${VM1_IP}:6379 ${VM2_IP}:6379 ${VM3_IP}:6379 \
  ${VM1_IP}:6380 ${VM2_IP}:6380 ${VM3_IP}:6380 \
  --cluster-replicas 1
```

**На вопрос "Can I set the above configuration?" отвечаем `yes`**

### 7. Проверяем работу кластера

```bash
# Подключаемся к любому узлу
redis-cli -c -h ${VM1_IP} -p 6379

# Проверяем статус кластера
CLUSTER INFO
CLUSTER NODES

# Тестируем запись/чтение
set test "hello"
get test
```

### 8. Настраиваем автозапуск (опционально)

Создаем systemd service для автозапуска:

```bash
sudo nano /etc/systemd/system/redis-cluster.service
```

```ini
[Unit]
Description=Redis Cluster
After=network.target

[Service]
Type=simple
User=redis
ExecStart=/usr/bin/redis-server /etc/redis/redis-cluster.conf
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable redis-cluster
sudo systemctl start redis-cluster
```

---

## Проверка результата

После выполнения всех шагов у вас будет:
- ✅ 3 шарда (мастера)
- ✅ 3 реплики 
- ✅ Автоматическая отказоустойчивость
- ✅ Распределенное хранение данных

**Для подключения приложений** используйте любые 2-3 ноды кластера в качестве точек входа.
