# Подробное руководство по Redis: Кластеризация, Шардирование, Персистентность, Rate Limiting и Sentinel

## 1. Кластеризация (Redis Cluster)

### Что такое Redis Cluster?

Redis Cluster - это встроенное решение для горизонтального масштабирования Redis, которое позволяет распределить данные между несколькими узлами без использования внешних прокси или шардинг-логики на стороне клиента.

### Архитектура Redis Cluster

#### Основные компоненты:

1. **Узлы (Nodes)**
   - Каждый узел - это отдельный экземпляр Redis
   - Все узлы соединены друг с другом (mesh-топология)
   - Каждый узел знает о всех других узлах в кластере

2. **Слоты (Hash Slots)**
   - Кластер разделен на 16384 слотов
   - Каждый ключ мапится на слот через CRC16(key) % 16384
   - Слоты распределяются между master-узлами

3. **Master и Replica узлы**
   - Master-узлы хранят данные и обрабатывают запросы
   - Replica-узлы реплицируют данные с master-узлов
   - При падении master, replica автоматически становится master

### Принцип работы

```
Ключ "user:123" → CRC16("user:123") = 12345 → Слот 12345 % 16384 = 12345
Слот 12345 → Находится на Master Node 2
Запрос → Направляется на Master Node 2
```

### Настройка Redis Cluster

#### Минимальная конфигурация (6 узлов: 3 master + 3 replica)

**Шаг 1: Создание конфигурационных файлов**

```bash
# Создаем директории для каждого узла
mkdir -p cluster-test/{7000,7001,7002,7003,7004,7005}

# Конфигурация для узла 7000
cat > cluster-test/7000/redis.conf <<EOF
port 7000
cluster-enabled yes
cluster-config-file nodes-7000.conf
cluster-node-timeout 5000
appendonly yes
dir /path/to/cluster-test/7000
EOF

# Аналогично для остальных узлов (7001-7005)
```

**Шаг 2: Запуск узлов**

```bash
# Запускаем все узлы
cd cluster-test/7000 && redis-server redis.conf &
cd cluster-test/7001 && redis-server redis.conf &
cd cluster-test/7002 && redis-server redis.conf &
cd cluster-test/7003 && redis-server redis.conf &
cd cluster-test/7004 && redis-server redis.conf &
cd cluster-test/7005 && redis-server redis.conf &
```

**Шаг 3: Создание кластера**

```bash
redis-cli --cluster create \
  127.0.0.1:7000 \
  127.0.0.1:7001 \
  127.0.0.1:7002 \
  127.0.0.1:7003 \
  127.0.0.1:7004 \
  127.0.0.1:7005 \
  --cluster-replicas 1
```

**Шаг 4: Проверка статуса кластера**

```bash
redis-cli -p 7000 cluster nodes
redis-cli -p 7000 cluster info
redis-cli -p 7000 cluster slots
```

### Распределение слотов

```bash
# Просмотр распределения слотов
redis-cli -p 7000 cluster slots

# Пример вывода:
# 1) 1) (integer) 0
#    2) (integer) 5460
#    3) 1) "127.0.0.1"
#       2) (integer) 7000
#    4) 1) "127.0.0.1"
#       2) (integer) 7003
# 2) 1) (integer) 5461
#    2) (integer) 10922
#    3) 1) "127.0.0.1"
#       2) (integer) 7001
#    4) 1) "127.0.0.1"
#       2) (integer) 7004
# 3) 1) (integer) 10923
#    2) (integer) 16383
#    3) 1) "127.0.0.1"
#       2) (integer) 7002
#    4) 1) "127.0.0.1"
#       2) (integer) 7005
```

### Работа с кластером

#### Подключение к кластеру

```bash
# Подключение с поддержкой кластера
redis-cli -c -p 7000

# Флаг -c включает режим кластера (автоматическая маршрутизация)
```

#### Примеры операций

```redis
# Запись данных (автоматически определяется узел)
127.0.0.1:7000> SET user:1000 "John Doe"
-> Redirected to slot [4087] located at 127.0.0.1:7001
OK

# Чтение данных
127.0.0.1:7001> GET user:1000
"John Doe"

# Множественные ключи (должны быть в одном слоте)
127.0.0.1:7000> MSET {user:1000}:name "John" {user:1000}:age 30
-> Redirected to slot [4087] located at 127.0.0.1:7001
OK
```

### Hash Tags для группировки ключей

```redis
# Использование hash tags для размещения связанных ключей на одном узле
SET {user:1000}:name "John"
SET {user:1000}:email "john@example.com"
SET {user:1000}:profile "..."

# Все ключи с {user:1000} попадут в один слот
```

### Управление кластером

#### Добавление нового узла

```bash
# 1. Запустить новый узел
redis-server --port 7006 --cluster-enabled yes

# 2. Добавить как master
redis-cli --cluster add-node 127.0.0.1:7006 127.0.0.1:7000

# 3. Перераспределить слоты
redis-cli --cluster reshard 127.0.0.1:7000
```

#### Добавление replica узла

```bash
redis-cli --cluster add-node \
  127.0.0.1:7006 127.0.0.1:7000 \
  --cluster-slave \
  --cluster-master-id <master-node-id>
```

#### Удаление узла

```bash
# 1. Переместить слоты с узла
redis-cli --cluster reshard 127.0.0.1:7000

# 2. Удалить узел
redis-cli --cluster del-node 127.0.0.1:7000 <node-id>
```

#### Перебалансировка кластера

```bash
# Автоматическая перебалансировка
redis-cli --cluster rebalance 127.0.0.1:7000

# С указанием весов узлов
redis-cli --cluster rebalance \
  --weight <node-id>=1.5 \
  127.0.0.1:7000
```

### Отказоустойчивость

#### Failover процесс

1. **Обнаружение отказа**
   - Узлы обмениваются ping-сообщениями каждые 1 секунду
   - Если узел не отвечает в течение `cluster-node-timeout`, он помечается как недоступный

2. **Кворум**
   - Для failover требуется кворум master-узлов
   - Кворум = (N/2) + 1, где N - количество master-узлов

3. **Автоматический failover**
   - Replica-узел становится master
   - Слоты переносятся на новый master
   - Клиенты получают обновленную конфигурацию

#### Ручной failover

```bash
# Инициировать failover на replica узле
redis-cli -p 7003 CLUSTER FAILOVER

# С таймаутом
redis-cli -p 7003 CLUSTER FAILOVER TAKEOVER
```

### Ограничения Redis Cluster

1. **Multi-key операции**
   - Все ключи должны быть в одном слоте
   - Используйте hash tags: `{tag}key`

2. **Транзакции**
   - Только для ключей в одном слоте
   - Используйте hash tags

3. **Pub/Sub**
   - Работает на всех узлах
   - Сообщения распространяются по всему кластеру

4. **Lua скрипты**
   - Все ключи должны быть в одном слоте
   - Используйте hash tags

### Мониторинг кластера

```bash
# Статус кластера
redis-cli -p 7000 cluster info

# Список узлов
redis-cli -p 7000 cluster nodes

# Проверка здоровья
redis-cli --cluster check 127.0.0.1:7000

# Исправление проблем
redis-cli --cluster fix 127.0.0.1:7000
```

### Программная работа с кластером

#### Python (redis-py-cluster)

```python
from rediscluster import RedisCluster

# Инициализация кластера
startup_nodes = [
    {"host": "127.0.0.1", "port": "7000"},
    {"host": "127.0.0.1", "port": "7001"},
    {"host": "127.0.0.1", "port": "7002"}
]

rc = RedisCluster(startup_nodes=startup_nodes, decode_responses=True)

# Операции
rc.set("key", "value")
value = rc.get("key")

# Использование hash tags
rc.mset({"{user:1000}:name": "John", "{user:1000}:age": "30"})
```

#### Node.js (ioredis)

```javascript
const Redis = require('ioredis');

const cluster = new Redis.Cluster([
  {
    host: '127.0.0.1',
    port: 7000,
  },
  {
    host: '127.0.0.1',
    port: 7001,
  },
  {
    host: '127.0.0.1',
    port: 7002,
  },
]);

await cluster.set('key', 'value');
const value = await cluster.get('key');
```

---

## 2. Шардирование (Sharding)

### Что такое шардирование?

Шардирование - это техника разделения данных на несколько частей (шардов) и распределения их по разным серверам для горизонтального масштабирования.

### Типы шардирования в Redis

#### 1. Redis Cluster (автоматическое шардирование)

Redis Cluster автоматически шардирует данные по слотам (16384 слота).

**Преимущества:**
- Автоматическое распределение
- Автоматический failover
- Прозрачная маршрутизация
- Встроенная репликация

**Недостатки:**
- Ограничения на multi-key операции
- Сложность настройки

#### 2. Ручное шардирование (Sharding на стороне клиента)

Клиент сам определяет, на какой шард отправить запрос.

### Алгоритмы шардирования

#### 1. Consistent Hashing

```python
import hashlib
import bisect

class ConsistentHash:
    def __init__(self, nodes, replicas=100):
        self.replicas = replicas
        self.ring = {}
        self.sorted_keys = []
        
        for node in nodes:
            for i in range(replicas):
                key = self._hash(f"{node}:{i}")
                self.ring[key] = node
                self.sorted_keys.append(key)
        
        self.sorted_keys.sort()
    
    def _hash(self, key):
        return int(hashlib.md5(key.encode()).hexdigest(), 16)
    
    def get_node(self, key):
        if not self.ring:
            return None
        
        hash_key = self._hash(key)
        idx = bisect.bisect_right(self.sorted_keys, hash_key)
        
        if idx == len(self.sorted_keys):
            idx = 0
        
        return self.ring[self.sorted_keys[idx]]

# Использование
nodes = ['redis1:6379', 'redis2:6379', 'redis3:6379']
ch = ConsistentHash(nodes)

node = ch.get_node('user:1000')
# Подключение к нужному узлу
```

#### 2. Range-based Sharding

```python
class RangeSharding:
    def __init__(self, shards):
        self.shards = shards
        self.shard_count = len(shards)
    
    def get_shard(self, key):
        # Простой пример: по первой цифре
        if key.isdigit():
            shard_index = int(key[0]) % self.shard_count
        else:
            shard_index = hash(key) % self.shard_count
        
        return self.shards[shard_index]

shards = [
    redis.Redis(host='redis1', port=6379),
    redis.Redis(host='redis2', port=6379),
    redis.Redis(host='redis3', port=6379)
]

rs = RangeSharding(shards)
shard = rs.get_shard('user:1000')
shard.set('user:1000', 'value')
```

#### 3. Directory-based Sharding

```python
class DirectorySharding:
    def __init__(self):
        self.directory = {}
        self.shards = {}
    
    def add_shard(self, shard_id, redis_client):
        self.shards[shard_id] = redis_client
    
    def map_key(self, key, shard_id):
        self.directory[key] = shard_id
    
    def get_shard(self, key):
        shard_id = self.directory.get(key)
        if shard_id:
            return self.shards[shard_id]
        # Fallback на consistent hashing
        return None

ds = DirectorySharding()
ds.add_shard('shard1', redis.Redis(host='redis1'))
ds.add_shard('shard2', redis.Redis(host='redis2'))
ds.map_key('user:1000', 'shard1')
```

### Шардирование по паттернам ключей

```python
class PatternBasedSharding:
    def __init__(self, shards):
        self.shards = shards
        self.patterns = {
            'user:*': 0,      # Все user ключи на shard 0
            'order:*': 1,     # Все order ключи на shard 1
            'product:*': 2,   # Все product ключи на shard 2
        }
    
    def get_shard(self, key):
        for pattern, shard_idx in self.patterns.items():
            if self._match_pattern(pattern, key):
                return self.shards[shard_idx]
        # Default shard
        return self.shards[0]
    
    def _match_pattern(self, pattern, key):
        # Простой pattern matching
        if '*' in pattern:
            prefix = pattern.replace('*', '')
            return key.startswith(prefix)
        return pattern == key
```

### Шардирование с использованием Redis Cluster

Redis Cluster использует алгоритм на основе CRC16:

```python
def get_slot(key):
    """Вычисляет слот для ключа в Redis Cluster"""
    import crc16
    
    # Обработка hash tags
    start = key.find('{')
    if start != -1:
        end = key.find('}', start + 1)
        if end != -1:
            key = key[start + 1:end]
    
    # CRC16 вычисление
    crc = crc16.crc16xmodem(key.encode('utf-8'))
    return crc % 16384

# Пример
slot = get_slot('user:1000')  # Слот для ключа
slot_with_tag = get_slot('{user:1000}:name')  # Слот для hash tag
```

### Миграция данных при шардировании

```python
class ShardMigrator:
    def __init__(self, source_shard, target_shard):
        self.source = source_shard
        self.target = target_shard
    
    def migrate_key(self, key):
        # Получаем данные
        value = self.source.get(key)
        if value is None:
            return False
        
        # Получаем TTL
        ttl = self.source.ttl(key)
        
        # Записываем в новый шард
        if ttl > 0:
            self.target.setex(key, ttl, value)
        else:
            self.target.set(key, value)
        
        # Удаляем из старого шарда
        self.source.delete(key)
        return True
    
    def migrate_range(self, pattern='*', batch_size=100):
        cursor = 0
        migrated = 0
        
        while True:
            cursor, keys = self.source.scan(cursor, match=pattern, count=batch_size)
            
            for key in keys:
                if self.migrate_key(key):
                    migrated += 1
            
            if cursor == 0:
                break
        
        return migrated
```

### Проблемы шардирования и решения

#### 1. Hotspots (горячие точки)

**Проблема:** Некоторые шарды получают больше нагрузки

**Решение:**
```python
# Использование более равномерного распределения
def better_hash(key):
    # Добавление случайного компонента
    import random
    random.seed(key)
    return hash(key) ^ random.randint(0, 2**32)
```

#### 2. Решардинг (изменение количества шардов)

**Проблема:** При добавлении/удалении шардов нужно перераспределить данные

**Решение:**
```python
class Rebalancer:
    def __init__(self, old_shards, new_shards):
        self.old_shards = old_shards
        self.new_shards = new_shards
    
    def rebalance(self):
        # 1. Определить новые маппинги
        mappings = self._calculate_mappings()
        
        # 2. Мигрировать данные
        for old_shard, keys in mappings.items():
            for key in keys:
                new_shard = self._get_new_shard(key)
                self._migrate_key(old_shard, new_shard, key)
    
    def _calculate_mappings(self):
        # Логика определения новых маппингов
        pass
```

#### 3. Транзакции и multi-key операции

**Проблема:** Ключи могут быть на разных шардах

**Решение:**
- Использовать hash tags для группировки
- Использовать двухфазный commit
- Ограничить транзакции одним шардом

---

## 3. Персистентность (RDB и AOF)

### Зачем нужна персистентность?

Redis хранит данные в памяти. При перезапуске сервера данные теряются, если не настроена персистентность. Персистентность позволяет сохранять данные на диск и восстанавливать их после перезапуска.

### RDB (Redis Database Backup)

#### Что такое RDB?

RDB - это снимок (snapshot) данных Redis в определенный момент времени в бинарном формате.

#### Как работает RDB?

1. **Создание снимка**
   - Redis форкает процесс
   - Дочерний процесс записывает данные на диск
   - Родительский процесс продолжает обслуживать запросы

2. **Формат файла**
   - Бинарный формат
   - Компактный размер
   - Быстрая загрузка

#### Настройка RDB

```conf
# redis.conf

# Сохранять снимок, если изменилось N ключей за M секунд
save 900 1      # Сохранить, если 1 ключ изменился за 900 секунд
save 300 10     # Сохранить, если 10 ключей изменились за 300 секунд
save 60 10000   # Сохранить, если 10000 ключей изменились за 60 секунд

# Имя файла RDB
dbfilename dump.rdb

# Директория для сохранения
dir /var/lib/redis

# Сжатие RDB файла
rdbcompression yes

# Проверка целостности при загрузке
rdbchecksum yes
```

#### Ручное создание RDB снимка

```bash
# Создать снимок немедленно
redis-cli SAVE

# Создать снимок в фоне (не блокирует сервер)
redis-cli BGSAVE

# Проверить статус BGSAVE
redis-cli LASTSAVE
```

#### Программное создание снимка

```python
import redis

r = redis.Redis(host='localhost', port=6379)

# Синхронный снимок (блокирует)
r.save()

# Асинхронный снимок
r.bgsave()

# Проверить время последнего снимка
last_save = r.lastsave()
```

#### Восстановление из RDB

```bash
# 1. Остановить Redis
redis-cli SHUTDOWN

# 2. Скопировать RDB файл в директорию Redis
cp backup.rdb /var/lib/redis/dump.rdb

# 3. Запустить Redis
redis-server /etc/redis/redis.conf

# Redis автоматически загрузит данные из dump.rdb
```

#### Преимущества RDB

1. **Компактность**
   - Меньший размер файла
   - Эффективное сжатие

2. **Производительность**
   - Быстрое создание снимка (fork процесс)
   - Быстрая загрузка данных

3. **Резервное копирование**
   - Удобно для бэкапов
   - Можно копировать файл на другой сервер

#### Недостатки RDB

1. **Потеря данных**
   - Данные между снимками могут быть потеряны
   - Зависит от частоты создания снимков

2. **Производительность**
   - SAVE блокирует сервер
   - BGSAVE использует память (copy-on-write)

3. **Размер**
   - При больших данных снимок может быть большим

### AOF (Append Only File)

#### Что такое AOF?

AOF - это лог всех команд записи, которые выполнялись в Redis. При перезапуске Redis воспроизводит эти команды для восстановления данных.

#### Как работает AOF?

1. **Запись команд**
   - Каждая команда записи добавляется в AOF файл
   - Команды записываются в текстовом формате

2. **Перезапись (Rewrite)**
   - Периодически AOF файл перезаписывается
   - Удаляются устаревшие команды
   - Оптимизируется размер файла

#### Настройка AOF

```conf
# redis.conf

# Включить AOF
appendonly yes

# Имя AOF файла
appendfilename "appendonly.aof"

# Директория для AOF
dir /var/lib/redis

# Политика синхронизации на диск
appendfsync everysec    # Синхронизировать каждую секунду (рекомендуется)
# appendfsync always    # Синхронизировать каждую команду (медленно, но безопасно)
# appendfsync no        # Не синхронизировать (быстро, но рискованно)

# Автоматическая перезапись AOF
auto-aof-rewrite-percentage 100    # Перезаписать, если размер вырос на 100%
auto-aof-rewrite-min-size 64mb     # Минимальный размер для перезаписи

# Загружать исправленный AOF при ошибках
aof-load-truncated yes
```

#### Политики синхронизации

1. **always**
   - Каждая команда синхронизируется на диск
   - Максимальная безопасность
   - Низкая производительность

2. **everysec** (рекомендуется)
   - Синхронизация каждую секунду
   - Баланс между безопасностью и производительностью
   - Потеря максимум 1 секунды данных

3. **no**
   - Операционная система решает, когда синхронизировать
   - Высокая производительность
   - Риск потери данных

#### Ручная перезапись AOF

```bash
# Запустить перезапись AOF
redis-cli BGREWRITEAOF

# Проверить статус
redis-cli INFO persistence
```

#### Программная перезапись AOF

```python
import redis

r = redis.Redis(host='localhost', port=6379)

# Запустить перезапись AOF
r.bgrewriteaof()

# Получить информацию о персистентности
info = r.info('persistence')
print(f"AOF size: {info['aof_current_size']}")
print(f"AOF base size: {info['aof_base_size']}")
```

#### Восстановление из AOF

```bash
# 1. Остановить Redis
redis-cli SHUTDOWN

# 2. Скопировать AOF файл
cp backup.aof /var/lib/redis/appendonly.aof

# 3. Запустить Redis
redis-server /etc/redis/redis.conf

# Redis автоматически загрузит данные из AOF
```

#### Преимущества AOF

1. **Долговечность**
   - Минимальная потеря данных
   - Можно настроить синхронизацию каждой команды

2. **Читаемость**
   - Текстовый формат
   - Можно редактировать вручную

3. **Восстановление**
   - Можно восстановить до любой точки времени
   - Можно исправить поврежденный файл

#### Недостатки AOF

1. **Размер файла**
   - AOF файл может быть больше RDB
   - Требуется перезапись для оптимизации

2. **Производительность**
   - Медленнее, чем RDB при загрузке
   - Синхронизация может замедлить запись

3. **Сложность**
   - Более сложный формат
   - Требует больше места на диске

### Комбинирование RDB и AOF

#### Рекомендуемая конфигурация

```conf
# redis.conf

# Включить RDB
save 900 1
save 300 10
save 60 10000

# Включить AOF
appendonly yes
appendfsync everysec

# Общие настройки
dir /var/lib/redis
dbfilename dump.rdb
appendfilename "appendonly.aof"
```

#### Преимущества комбинации

1. **RDB для быстрого восстановления**
   - Быстрая загрузка при перезапуске
   - Компактные снимки для бэкапов

2. **AOF для минимальной потери данных**
   - Защита от потери данных между снимками
   - Восстановление до последней команды

3. **Гибкость**
   - Можно использовать оба метода
   - Можно переключаться между методами

### Мониторинг персистентности

```bash
# Получить информацию о персистентности
redis-cli INFO persistence

# Пример вывода:
# rdb_changes_since_last_save:0
# rdb_bgsave_in_progress:0
# rdb_last_save_time:1234567890
# rdb_last_bgsave_status:ok
# rdb_last_bgsave_time_sec:1
# aof_enabled:1
# aof_rewrite_in_progress:0
# aof_last_rewrite_time_sec:0
# aof_current_size:123456
# aof_base_size:100000
# aof_pending_rewrite:0
```

### Резервное копирование

#### Скрипт автоматического бэкапа

```bash
#!/bin/bash
# backup-redis.sh

REDIS_HOST="localhost"
REDIS_PORT=6379
BACKUP_DIR="/backup/redis"
DATE=$(date +%Y%m%d_%H%M%S)

# Создать директорию для бэкапа
mkdir -p $BACKUP_DIR

# Создать RDB снимок
redis-cli -h $REDIS_HOST -p $REDIS_PORT BGSAVE

# Ждать завершения BGSAVE
while [ $(redis-cli -h $REDIS_HOST -p $REDIS_PORT LASTSAVE) -lt $(date +%s) ]; do
    sleep 1
done

# Скопировать RDB файл
REDIS_DIR=$(redis-cli -h $REDIS_HOST -p $REDIS_PORT CONFIG GET dir | tail -1)
cp $REDIS_DIR/dump.rdb $BACKUP_DIR/dump_$DATE.rdb

# Скопировать AOF файл (если включен)
if redis-cli -h $REDIS_HOST -p $REDIS_PORT CONFIG GET appendonly | grep -q "yes"; then
    cp $REDIS_DIR/appendonly.aof $BACKUP_DIR/appendonly_$DATE.aof
fi

# Удалить старые бэкапы (старше 7 дней)
find $BACKUP_DIR -name "dump_*.rdb" -mtime +7 -delete
find $BACKUP_DIR -name "appendonly_*.aof" -mtime +7 -delete

echo "Backup completed: $BACKUP_DIR"
```

#### Восстановление из бэкапа

```bash
#!/bin/bash
# restore-redis.sh

BACKUP_FILE=$1
REDIS_DIR="/var/lib/redis"

if [ -z "$BACKUP_FILE" ]; then
    echo "Usage: $0 <backup_file>"
    exit 1
fi

# Остановить Redis
redis-cli SHUTDOWN

# Скопировать бэкап
if [[ $BACKUP_FILE == *.rdb ]]; then
    cp $BACKUP_FILE $REDIS_DIR/dump.rdb
elif [[ $BACKUP_FILE == *.aof ]]; then
    cp $BACKUP_FILE $REDIS_DIR/appendonly.aof
else
    echo "Unknown backup format"
    exit 1
fi

# Запустить Redis
redis-server /etc/redis/redis.conf

echo "Restore completed"
```

### Оптимизация персистентности

#### Для RDB

```conf
# Использовать сжатие
rdbcompression yes

# Оптимизировать частоту снимков
save 900 1      # Для продакшена
save 300 10     # Для разработки
```

#### Для AOF

```conf
# Использовать everysec для баланса
appendfsync everysec

# Настроить автоматическую перезапись
auto-aof-rewrite-percentage 100
auto-aof-rewrite-min-size 64mb
```

---

## 4. Rate Limiting в контексте Redis

### Что такое Rate Limiting?

Rate Limiting (ограничение частоты запросов) - это техника контроля количества запросов от клиента за определенный период времени. Используется для защиты от злоупотреблений, DDoS-атак и обеспечения справедливого использования ресурсов.

### Зачем использовать Redis для Rate Limiting?

1. **Атомарность операций**
   - Гарантирует корректность счетчиков
   - Нет race conditions

2. **Производительность**
   - Быстрые операции в памяти
   - Низкая задержка

3. **Распределенность**
   - Работает в кластерной среде
   - Общие счетчики для нескольких серверов

4. **TTL (Time To Live)**
   - Автоматическое истечение ключей
   - Не требует очистки вручную

### Алгоритмы Rate Limiting

#### 1. Fixed Window (Фиксированное окно)

**Принцип:** Счетчик запросов в фиксированном временном окне (например, минута, час).

```python
import redis
import time

r = redis.Redis(host='localhost', port=6379, decode_responses=True)

def fixed_window_rate_limit(key, limit, window_seconds):
    """
    Fixed Window Rate Limiting
    
    Args:
        key: Идентификатор клиента (IP, user_id и т.д.)
        limit: Максимальное количество запросов
        window_seconds: Размер окна в секундах
    
    Returns:
        tuple: (allowed: bool, remaining: int, reset_time: int)
    """
    # Ключ для окна (например, "ratelimit:user:123:1609459200")
    window = int(time.time() / window_seconds)
    redis_key = f"ratelimit:{key}:{window}"
    
    # Увеличить счетчик
    current = r.incr(redis_key)
    
    # Установить TTL при первом запросе
    if current == 1:
        r.expire(redis_key, window_seconds)
    
    # Проверить лимит
    allowed = current <= limit
    remaining = max(0, limit - current)
    reset_time = (window + 1) * window_seconds
    
    return allowed, remaining, reset_time

# Использование
allowed, remaining, reset = fixed_window_rate_limit("user:123", limit=100, window_seconds=60)
if allowed:
    print(f"Request allowed. Remaining: {remaining}")
else:
    print(f"Rate limit exceeded. Reset at: {reset}")
```

**Проблема:** Burst в начале нового окна (например, 100 запросов в последнюю секунду старого окна + 100 в первую секунду нового = 200 за 2 секунды).

#### 2. Sliding Window (Скользящее окно)

**Принцип:** Отслеживание запросов в скользящем окне времени.

##### Вариант A: Sliding Window Log

```python
def sliding_window_log_rate_limit(key, limit, window_seconds):
    """
    Sliding Window Log Rate Limiting
    
    Хранит временные метки всех запросов
    """
    now = time.time()
    redis_key = f"ratelimit:log:{key}"
    
    # Удалить старые записи (за пределами окна)
    cutoff = now - window_seconds
    r.zremrangebyscore(redis_key, 0, cutoff)
    
    # Добавить текущий запрос
    r.zadd(redis_key, {str(now): now})
    r.expire(redis_key, window_seconds)
    
    # Подсчитать запросы в окне
    count = r.zcard(redis_key)
    
    allowed = count <= limit
    remaining = max(0, limit - count)
    
    # Время до следующего разрешенного запроса
    if not allowed:
        oldest = r.zrange(redis_key, 0, 0, withscores=True)
        if oldest:
            reset_time = int(oldest[0][1] + window_seconds)
        else:
            reset_time = int(now + window_seconds)
    else:
        reset_time = int(now + window_seconds)
    
    return allowed, remaining, reset_time
```

**Недостаток:** Использует много памяти (хранит все временные метки).

##### Вариант B: Sliding Window Counter

```python
def sliding_window_counter_rate_limit(key, limit, window_seconds):
    """
    Sliding Window Counter Rate Limiting
    
    Использует несколько подсчетов для аппроксимации
    """
    now = time.time()
    # Разделить окно на сегменты (например, 10 сегментов)
    segments = 10
    segment_size = window_seconds / segments
    current_segment = int(now / segment_size)
    
    redis_key = f"ratelimit:counter:{key}"
    
    # Увеличить счетчик текущего сегмента
    r.zincrby(redis_key, 1, current_segment)
    
    # Удалить старые сегменты
    cutoff_segment = current_segment - segments
    r.zremrangebyscore(redis_key, 0, cutoff_segment)
    
    # Подсчитать общее количество запросов
    count = sum(int(score) for score in r.zrange(redis_key, 0, -1, withscores=False))
    
    r.expire(redis_key, window_seconds)
    
    allowed = count <= limit
    remaining = max(0, limit - count)
    reset_time = int((current_segment + 1) * segment_size)
    
    return allowed, remaining, reset_time
```

#### 3. Token Bucket (Ведро токенов)

**Принцип:** Ведро наполняется токенами с постоянной скоростью. Каждый запрос потребляет токен.

```python
def token_bucket_rate_limit(key, capacity, refill_rate, refill_period=1):
    """
    Token Bucket Rate Limiting
    
    Args:
        key: Идентификатор клиента
        capacity: Максимальная емкость ведра (токенов)
        refill_rate: Количество токенов, добавляемых за период
        refill_period: Период пополнения в секундах
    """
    now = time.time()
    redis_key = f"ratelimit:bucket:{key}"
    
    # Lua скрипт для атомарной операции
    lua_script = """
    local key = KEYS[1]
    local capacity = tonumber(ARGV[1])
    local refill_rate = tonumber(ARGV[2])
    local refill_period = tonumber(ARGV[3])
    local now = tonumber(ARGV[4])
    
    local bucket = redis.call('HMGET', key, 'tokens', 'last_refill')
    local tokens = tonumber(bucket[1]) or capacity
    local last_refill = tonumber(bucket[2]) or now
    
    -- Пополнить токены
    local elapsed = now - last_refill
    local tokens_to_add = math.floor(elapsed / refill_period * refill_rate)
    tokens = math.min(capacity, tokens + tokens_to_add)
    last_refill = now - (elapsed % refill_period)
    
    -- Проверить, есть ли токены
    local allowed = tokens >= 1
    if allowed then
        tokens = tokens - 1
    end
    
    -- Сохранить состояние
    redis.call('HMSET', key, 'tokens', tokens, 'last_refill', last_refill)
    redis.call('EXPIRE', key, math.ceil(capacity / refill_rate * refill_period))
    
    return {allowed, tokens, last_refill + refill_period}
    """
    
    result = r.eval(lua_script, 1, redis_key, capacity, refill_rate, refill_period, now)
    
    allowed = bool(result[0])
    remaining = int(result[1])
    reset_time = int(result[2])
    
    return allowed, remaining, reset_time

# Использование
# 100 токенов, пополнение 10 токенов в секунду
allowed, remaining, reset = token_bucket_rate_limit(
    "user:123", 
    capacity=100, 
    refill_rate=10, 
    refill_period=1
)
```

**Преимущества:**
- Позволяет кратковременные всплески (burst)
- Более гибкий, чем fixed window

#### 4. Leaky Bucket (Протекающее ведро)

**Принцип:** Запросы добавляются в очередь с фиксированной скоростью обработки.

```python
def leaky_bucket_rate_limit(key, capacity, leak_rate):
    """
    Leaky Bucket Rate Limiting
    
    Args:
        key: Идентификатор клиента
        capacity: Максимальная емкость ведра
        leak_rate: Скорость утечки (запросов в секунду)
    """
    now = time.time()
    redis_key = f"ratelimit:leaky:{key}"
    
    lua_script = """
    local key = KEYS[1]
    local capacity = tonumber(ARGV[1])
    local leak_rate = tonumber(ARGV[2])
    local now = tonumber(ARGV[3])
    
    local bucket = redis.call('HMGET', key, 'level', 'last_leak')
    local level = tonumber(bucket[1]) or 0
    local last_leak = tonumber(bucket[2]) or now
    
    -- Утечка (обработка запросов)
    local elapsed = now - last_leak
    local leaked = math.floor(elapsed * leak_rate)
    level = math.max(0, level - leaked)
    last_leak = now
    
    -- Проверить, есть ли место
    local allowed = level < capacity
    if allowed then
        level = level + 1
    end
    
    -- Сохранить состояние
    redis.call('HMSET', key, 'level', level, 'last_leak', last_leak)
    redis.call('EXPIRE', key, math.ceil(capacity / leak_rate))
    
    return {allowed, capacity - level, now + (capacity - level) / leak_rate}
    """
    
    result = r.eval(lua_script, 1, redis_key, capacity, leak_rate, now)
    
    allowed = bool(result[0])
    remaining = int(result[1])
    reset_time = int(result[2])
    
    return allowed, remaining, reset_time
```

### Реализация Rate Limiting с использованием Redis

#### Универсальный класс Rate Limiter

```python
import redis
import time
from typing import Tuple, Optional

class RateLimiter:
    def __init__(self, redis_client, algorithm='sliding_window'):
        self.redis = redis_client
        self.algorithm = algorithm
    
    def is_allowed(
        self, 
        key: str, 
        limit: int, 
        window_seconds: int,
        **kwargs
    ) -> Tuple[bool, int, int]:
        """
        Проверить, разрешен ли запрос
        
        Returns:
            (allowed, remaining, reset_time)
        """
        if self.algorithm == 'fixed_window':
            return self._fixed_window(key, limit, window_seconds)
        elif self.algorithm == 'sliding_window':
            return self._sliding_window(key, limit, window_seconds)
        elif self.algorithm == 'token_bucket':
            capacity = kwargs.get('capacity', limit)
            refill_rate = kwargs.get('refill_rate', limit / window_seconds)
            return self._token_bucket(key, capacity, refill_rate)
        else:
            raise ValueError(f"Unknown algorithm: {self.algorithm}")
    
    def _fixed_window(self, key: str, limit: int, window_seconds: int):
        window = int(time.time() / window_seconds)
        redis_key = f"ratelimit:fw:{key}:{window}"
        
        current = self.redis.incr(redis_key)
        if current == 1:
            self.redis.expire(redis_key, window_seconds)
        
        allowed = current <= limit
        remaining = max(0, limit - current)
        reset_time = (window + 1) * window_seconds
        
        return allowed, remaining, reset_time
    
    def _sliding_window(self, key: str, limit: int, window_seconds: int):
        now = time.time()
        redis_key = f"ratelimit:sw:{key}"
        
        # Lua скрипт для атомарности
        lua_script = """
        local key = KEYS[1]
        local limit = tonumber(ARGV[1])
        local window = tonumber(ARGV[2])
        local now = tonumber(ARGV[3])
        
        -- Удалить старые записи
        redis.call('ZREMRANGEBYSCORE', key, 0, now - window)
        
        -- Подсчитать текущие запросы
        local count = redis.call('ZCARD', key)
        
        if count < limit then
            -- Добавить текущий запрос
            redis.call('ZADD', key, now, now)
            redis.call('EXPIRE', key, window)
            return {1, limit - count - 1, now + window}
        else
            -- Получить время самого старого запроса
            local oldest = redis.call('ZRANGE', key, 0, 0, 'WITHSCORES')
            local reset_time = now + window
            if oldest[2] then
                reset_time = tonumber(oldest[2]) + window
            end
            return {0, 0, reset_time}
        end
        """
        
        result = self.redis.eval(
            lua_script, 
            1, 
            redis_key, 
            limit, 
            window_seconds, 
            now
        )
        
        allowed = bool(result[0])
        remaining = int(result[1])
        reset_time = int(result[2])
        
        return allowed, remaining, reset_time
    
    def _token_bucket(self, key: str, capacity: int, refill_rate: float):
        now = time.time()
        redis_key = f"ratelimit:tb:{key}"
        
        lua_script = """
        local key = KEYS[1]
        local capacity = tonumber(ARGV[1])
        local refill_rate = tonumber(ARGV[2])
        local now = tonumber(ARGV[3])
        
        local bucket = redis.call('HMGET', key, 'tokens', 'last_refill')
        local tokens = tonumber(bucket[1]) or capacity
        local last_refill = tonumber(bucket[2]) or now
        
        local elapsed = now - last_refill
        local tokens_to_add = math.floor(elapsed * refill_rate)
        tokens = math.min(capacity, tokens + tokens_to_add)
        last_refill = now - (elapsed % (1 / refill_rate))
        
        local allowed = tokens >= 1
        if allowed then
            tokens = tokens - 1
        end
        
        redis.call('HMSET', key, 'tokens', tokens, 'last_refill', last_refill)
        redis.call('EXPIRE', key, math.ceil(capacity / refill_rate))
        
        return {allowed and 1 or 0, math.floor(tokens), last_refill + 1 / refill_rate}
        """
        
        result = self.redis.eval(
            lua_script, 
            1, 
            redis_key, 
            capacity, 
            refill_rate, 
            now
        )
        
        allowed = bool(result[0])
        remaining = int(result[1])
        reset_time = int(result[2])
        
        return allowed, remaining, reset_time

# Использование
r = redis.Redis(host='localhost', port=6379, decode_responses=True)
limiter = RateLimiter(r, algorithm='sliding_window')

allowed, remaining, reset = limiter.is_allowed(
    key="user:123",
    limit=100,
    window_seconds=60
)
```

### Rate Limiting в веб-приложениях

#### Flask middleware

```python
from flask import Flask, request, jsonify
from functools import wraps
import redis

app = Flask(__name__)
redis_client = redis.Redis(host='localhost', port=6379, decode_responses=True)
limiter = RateLimiter(redis_client, algorithm='sliding_window')

def rate_limit(limit, window_seconds):
    def decorator(f):
        @wraps(f)
        def decorated_function(*args, **kwargs):
            # Получить идентификатор клиента
            client_id = request.remote_addr
            if hasattr(request, 'user') and request.user:
                client_id = f"user:{request.user.id}"
            
            allowed, remaining, reset = limiter.is_allowed(
                key=client_id,
                limit=limit,
                window_seconds=window_seconds
            )
            
            if not allowed:
                return jsonify({
                    'error': 'Rate limit exceeded',
                    'retry_after': reset - int(time.time())
                }), 429
            
            # Добавить заголовки
            response = f(*args, **kwargs)
            response.headers['X-RateLimit-Limit'] = str(limit)
            response.headers['X-RateLimit-Remaining'] = str(remaining)
            response.headers['X-RateLimit-Reset'] = str(reset)
            
            return response
        return decorated_function
    return decorator

@app.route('/api/data')
@rate_limit(limit=100, window_seconds=60)
def get_data():
    return jsonify({'data': 'some data'})
```

#### Django middleware

```python
# middleware.py
import time
from django.http import JsonResponse
from django.utils.deprecation import MiddlewareMixin
import redis

class RateLimitMiddleware(MiddlewareMixin):
    def __init__(self, get_response):
        self.get_response = get_response
        self.redis_client = redis.Redis(host='localhost', port=6379, decode_responses=True)
        self.limiter = RateLimiter(self.redis_client, algorithm='sliding_window')
    
    def process_request(self, request):
        # Пропустить для определенных путей
        if request.path.startswith('/admin/'):
            return None
        
        client_id = self.get_client_id(request)
        allowed, remaining, reset = self.limiter.is_allowed(
            key=client_id,
            limit=100,
            window_seconds=60
        )
        
        if not allowed:
            return JsonResponse({
                'error': 'Rate limit exceeded',
                'retry_after': reset - int(time.time())
            }, status=429)
        
        # Добавить заголовки
        response = self.get_response(request)
        response['X-RateLimit-Limit'] = '100'
        response['X-RateLimit-Remaining'] = str(remaining)
        response['X-RateLimit-Reset'] = str(reset)
        
        return response
    
    def get_client_id(self, request):
        if hasattr(request, 'user') and request.user.is_authenticated:
            return f"user:{request.user.id}"
        return f"ip:{request.META.get('REMOTE_ADDR')}"
```

### Многоуровневый Rate Limiting

```python
class MultiTierRateLimiter:
    def __init__(self, redis_client):
        self.redis = redis_client
        self.limiter = RateLimiter(redis_client, algorithm='sliding_window')
    
    def is_allowed(self, key: str, tiers: list) -> Tuple[bool, dict]:
        """
        tiers: [
            {'limit': 1000, 'window': 3600},  # 1000 запросов в час
            {'limit': 100, 'window': 60},     # 100 запросов в минуту
            {'limit': 10, 'window': 1}        # 10 запросов в секунду
        ]
        """
        results = {}
        
        for tier in tiers:
            allowed, remaining, reset = self.limiter.is_allowed(
                key=f"{key}:{tier['window']}",
                limit=tier['limit'],
                window_seconds=tier['window']
            )
            
            results[f"{tier['window']}s"] = {
                'allowed': allowed,
                'remaining': remaining,
                'reset': reset
            }
            
            if not allowed:
                return False, results
        
        return True, results

# Использование
multi_limiter = MultiTierRateLimiter(redis_client)
allowed, details = multi_limiter.is_allowed(
    key="user:123",
    tiers=[
        {'limit': 1000, 'window': 3600},
        {'limit': 100, 'window': 60},
        {'limit': 10, 'window': 1}
    ]
)
```

### Rate Limiting по разным критериям

```python
class AdvancedRateLimiter:
    def __init__(self, redis_client):
        self.redis = redis_client
        self.limiter = RateLimiter(redis_client)
    
    def check_rate_limit(self, request_info: dict) -> Tuple[bool, dict]:
        """
        request_info: {
            'ip': '192.168.1.1',
            'user_id': 123,
            'endpoint': '/api/data',
            'method': 'POST'
        }
        """
        checks = []
        
        # По IP
        if 'ip' in request_info:
            allowed, remaining, reset = self.limiter.is_allowed(
                key=f"ip:{request_info['ip']}",
                limit=1000,
                window_seconds=3600
            )
            checks.append(('ip', allowed, remaining, reset))
        
        # По пользователю
        if 'user_id' in request_info:
            allowed, remaining, reset = self.limiter.is_allowed(
                key=f"user:{request_info['user_id']}",
                limit=100,
                window_seconds=60
            )
            checks.append(('user', allowed, remaining, reset))
        
        # По endpoint
        if 'endpoint' in request_info:
            allowed, remaining, reset = self.limiter.is_allowed(
                key=f"endpoint:{request_info['endpoint']}:{request_info.get('ip')}",
                limit=50,
                window_seconds=60
            )
            checks.append(('endpoint', allowed, remaining, reset))
        
        # Все проверки должны пройти
        all_allowed = all(check[1] for check in checks)
        
        return all_allowed, {
            check[0]: {
                'allowed': check[1],
                'remaining': check[2],
                'reset': check[3]
            }
            for check in checks
        }
```

---

## 5. Redis Sentinel

### Что такое Redis Sentinel?

Redis Sentinel - это система мониторинга и управления высокой доступностью (High Availability) для Redis. Sentinel автоматически обнаруживает отказы master-узлов и выполняет автоматический failover, переключая replica на роль master.

### Зачем нужен Redis Sentinel?

1. **Автоматический failover**
   - Обнаружение отказа master
   - Автоматическое переключение на replica

2. **Мониторинг**
   - Постоянный мониторинг состояния узлов
   - Уведомления о проблемах

3. **Конфигурационный провайдер**
   - Клиенты получают актуальную конфигурацию
   - Автоматическое обновление при изменениях

4. **Уведомления**
   - Уведомления о событиях (failover, смена ролей)

### Архитектура Redis Sentinel

```
┌─────────────┐
│   Client    │
└──────┬──────┘
       │
       ▼
┌─────────────────┐
│  Sentinel 1     │◄─────┐
│  (Quorum)       │      │
└─────────────────┘      │
                         │
┌─────────────────┐      │  Sentinel обмениваются
│  Sentinel 2     │◄─────┤  информацией
│  (Quorum)       │      │
└─────────────────┘      │
                         │
┌─────────────────┐      │
│  Sentinel 3     │◄─────┘
│  (Quorum)       │
└─────────────────┘
       │
       ▼
┌─────────────┐    ┌─────────────┐
│   Master    │───►│   Replica   │
│  (Redis)    │    │   (Redis)   │
└─────────────┘    └─────────────┘
```

### Настройка Redis Sentinel

#### Шаг 1: Настройка Redis Master и Replica

**Master конфигурация (redis-master.conf):**
```conf
port 6379
bind 0.0.0.0
dir /var/lib/redis
dbfilename dump.rdb
appendonly yes
```

**Replica конфигурация (redis-replica.conf):**
```conf
port 6380
bind 0.0.0.0
dir /var/lib/redis-replica
replicaof 127.0.0.1 6379
```

#### Шаг 2: Настройка Sentinel

**sentinel.conf:**
```conf
# Порт Sentinel
port 26379

# Мониторинг master с именем "mymaster"
# Формат: sentinel monitor <master-name> <ip> <port> <quorum>
sentinel monitor mymaster 127.0.0.1 6379 2

# Пароль для master (если используется)
# sentinel auth-pass mymaster mypassword

# Время, после которого master считается недоступным (мс)
sentinel down-after-milliseconds mymaster 5000

# Параллельные репликации во время failover
sentinel parallel-syncs mymaster 1

# Таймаут failover (мс)
sentinel failover-timeout mymaster 10000

# Уведомления (опционально)
# sentinel notification-script mymaster /path/to/script.sh
# sentinel client-reconfig-script mymaster /path/to/script.sh

# Логирование
logfile /var/log/redis/sentinel.log
```

#### Шаг 3: Запуск сервисов

```bash
# Запустить Master
redis-server redis-master.conf

# Запустить Replica
redis-server redis-replica.conf

# Запустить Sentinel (3 экземпляра для кворума)
redis-sentinel sentinel.conf &
redis-sentinel sentinel.conf --port 26380 &
redis-sentinel sentinel.conf --port 26381 &
```

### Команды Sentinel

#### Проверка статуса

```bash
# Подключиться к Sentinel
redis-cli -p 26379

# Получить информацию о master
SENTINEL masters

# Получить информацию о конкретном master
SENTINEL master mymaster

# Получить список replicas
SENTINEL replicas mymaster

# Получить список sentinels
SENTINEL sentinels mymaster

# Получить адрес текущего master
SENTINEL get-master-addr-by-name mymaster
```

#### Управление

```bash
# Принудительный failover
SENTINEL failover mymaster

# Сброс состояния (после ручного изменения конфигурации)
SENTINEL reset mymaster

# Проверить, является ли узел master
SENTINEL is-master-down-by-addr 127.0.0.1 6379
```

### Процесс Failover

#### 1. Обнаружение отказа (SDOWN - Subjectively Down)

- Каждый Sentinel отправляет PING каждые 1 секунду
- Если нет ответа в течение `down-after-milliseconds`, узел помечается как SDOWN

#### 2. Кворум (ODOWN - Objectively Down)

- Sentinel запрашивает у других Sentinels подтверждение
- Если кворум Sentinels согласен, узел помечается как ODOWN
- Кворум = количество Sentinels, указанное в конфигурации

#### 3. Выбор нового Master

- Sentinels выбирают лучшую replica для promotion
- Критерии выбора:
  - Приоритет (replica-priority)
  - Смещение репликации (replication offset)
  - Время работы

#### 4. Failover

- Выбранная replica становится master
- Остальные replicas реконфигурируются на новый master
- Старый master (если вернется) становится replica

### Программная работа с Sentinel

#### Python (redis-py)

```python
from redis.sentinel import Sentinel

# Подключение к Sentinel
sentinel = Sentinel([
    ('localhost', 26379),
    ('localhost', 26380),
    ('localhost', 26381)
], socket_timeout=0.1)

# Получить master
master = sentinel.master_for('mymaster', socket_timeout=0.1, password='mypassword')

# Получить replica (для чтения)
slave = sentinel.slave_for('mymaster', socket_timeout=0.1, password='mypassword')

# Операции
master.set('key', 'value')
value = slave.get('key')

# Автоматическое переподключение при failover
# redis-py автоматически получает новый адрес master от Sentinel
```

#### Node.js (ioredis)

```javascript
const Redis = require('ioredis');

const sentinel = new Redis({
  sentinels: [
    { host: 'localhost', port: 26379 },
    { host: 'localhost', port: 26380 },
    { host: 'localhost', port: 26381 }
  ],
  name: 'mymaster',
  password: 'mypassword'
});

// Операции
await sentinel.set('key', 'value');
const value = await sentinel.get('key');

// Слушатель событий failover
sentinel.on('+switch-master', (masterName, oldMaster, newMaster) => {
  console.log(`Master switched from ${oldMaster} to ${newMaster}`);
});
```

### Конфигурация для продакшена

#### Множественные Master группы

```conf
# sentinel.conf

# Первая группа
sentinel monitor db1 192.168.1.10 6379 2
sentinel down-after-milliseconds db1 5000
sentinel failover-timeout db1 10000
sentinel parallel-syncs db1 1

# Вторая группа
sentinel monitor db2 192.168.1.20 6379 2
sentinel down-after-milliseconds db2 5000
sentinel failover-timeout db2 10000
sentinel parallel-syncs db2 1
```

#### Безопасность

```conf
# Пароль для Sentinel (защита от несанкционированного доступа)
requirepass sentinel_password

# Пароль для master
sentinel auth-pass mymaster redis_password

# Защита от подделки конфигурации
sentinel deny-scripts-reconfig yes
```

#### Мониторинг и уведомления

```conf
# Скрипт уведомлений
sentinel notification-script mymaster /usr/local/bin/notify.sh

# Скрипт реконфигурации (для обновления конфигурации приложений)
sentinel client-reconfig-script mymaster /usr/local/bin/reconfig.sh
```

**notify.sh:**
```bash
#!/bin/bash
# Уведомление о событиях Sentinel

MASTER_NAME=$1
EVENT_TYPE=$2
MASTER_IP=$3
MASTER_PORT=$4

case $EVENT_TYPE in
    +sdown)
        echo "Master $MASTER_NAME is subjectively down"
        # Отправить уведомление (email, Slack, etc.)
        ;;
    +odown)
        echo "Master $MASTER_NAME is objectively down"
        ;;
    +switch-master)
        echo "Master switched to $MASTER_IP:$MASTER_PORT"
        ;;
    +failover-end)
        echo "Failover completed"
        ;;
esac
```

### Мониторинг Sentinel

```bash
# Получить информацию о Sentinel
redis-cli -p 26379 INFO sentinel

# Пример вывода:
# sentinel_masters:1
# sentinel_tilt:0
# sentinel_running_scripts:0
# sentinel_scripts_queue_length:0
# sentinel_simulate_failure_flags:0
# master0:name=mymaster,status=ok,address=127.0.0.1:6379,slaves=1,sentinels=3
```

### Лучшие практики

1. **Количество Sentinels**
   - Минимум 3 для кворума
   - Нечетное количество (3, 5, 7)
   - Размещать на разных серверах

2. **Сеть**
   - Sentinels должны быть в одной сети с Redis
   - Минимизировать задержку сети
   - Использовать надежные сетевые соединения

3. **Мониторинг**
   - Настроить уведомления
   - Мониторить логи Sentinel
   - Отслеживать метрики

4. **Тестирование**
   - Регулярно тестировать failover
   - Проверять восстановление после сбоев
   - Валидировать автоматическую реконфигурацию

### Сравнение: Sentinel vs Cluster

| Характеристика | Sentinel | Cluster |
|----------------|----------|---------|
| Масштабирование | Вертикальное | Горизонтальное |
| Шардирование | Нет | Да (автоматическое) |
| Failover | Автоматический | Автоматический |
| Сложность | Проще | Сложнее |
| Использование | HA для одного master | Масштабирование данных |
| Multi-key операции | Полная поддержка | Ограничения |

### Интеграция с приложениями

#### Django settings

```python
# settings.py
CACHES = {
    'default': {
        'BACKEND': 'django_redis.cache.RedisCache',
        'LOCATION': [
            'redis://127.0.0.1:26379/0',
            'redis://127.0.0.1:26380/0',
            'redis://127.0.0.1:26381/0',
        ],
        'OPTIONS': {
            'CLIENT_CLASS': 'django_redis.client.SentinelClient',
            'SENTINELS': [
                ('127.0.0.1', 26379),
                ('127.0.0.1', 26380),
                ('127.0.0.1', 26381),
            ],
            'SENTINEL_KWARGS': {
                'password': 'sentinel_password',
            },
            'MASTER_NAME': 'mymaster',
            'PASSWORD': 'redis_password',
        }
    }
}
```

---

## Заключение

Каждый из этих компонентов Redis решает важные задачи:

- **Redis Cluster** - для горизонтального масштабирования и распределения данных
- **Шардирование** - для разделения данных по нескольким серверам
- **Персистентность (RDB/AOF)** - для сохранения данных на диск
- **Rate Limiting** - для контроля частоты запросов
- **Redis Sentinel** - для обеспечения высокой доступности

Правильное использование этих технологий позволяет создать надежную, масштабируемую и производительную систему на базе Redis.
