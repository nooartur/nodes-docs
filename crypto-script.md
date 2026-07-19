# crypto-script.md

# Crypto Subsystem Implementation Script

## Status

Required

## Purpose

Реализовать криптографическую подсистему Nodes поэтапно, без изменения архитектурной концепции.

Основной принцип проекта:

> Нода никогда не должна терять возможность восстановить защищённую связь с другой нодой даже после полной потери локальных криптографических данных.

При этом должна существовать возможность постепенно повышать уровень секретности за счёт добровольной смены общего секрета.

---

# Stage 1. Initial Secrets

Каждая пара нод имеет два независимых направленных исходных секрета.

Направление A > B

```text
initial_secret_AB =
HKDF("noo", node_id_A, node_id_B, 0)
```

Направление B > A

```text
initial_secret_BA =
HKDF("noo", node_id_B, node_id_A, 0)
```

Особенности:

* initial_secret никогда не записывается на диск;
* initial_secret всегда вычисляется математически;
* после полного удаления файлов нода должна получить тот же результат;
* существуют два различных секрета для двух направлений передачи.

Важно понимать:

initial_secret не считается приватным криптографическим секретом.

Это вечный bootstrap-секрет системы.

Он обеспечивает:

* восстановление связи;
* совместимость;
* непрерывность работы сети.

---

# Stage 2. Session Keys

Для каждой новой сессии строятся отдельные сессионные ключи.

Направление A > B

```text
session_key_AB =
HKDF(secret_AB,
     node_id_A,
     node_id_B,
     session_nonce)
```

Направление B > A

```text
session_key_BA =
HKDF(secret_BA,
     node_id_B,
     node_id_A,
     session_nonce)
```

где

```text
secret_AB =
initial_secret_AB
или
current_secret_AB
```

в зависимости от состояния соединения.

session_nonce (или timestamp) сообщает принимающая сторона.

Он обеспечивает уникальность каждой новой сессии.

session_nonce не считается секретом.

---

# Stage 3. RouteManager

RouteManager должен хранить два независимых сессионных ключа.

Для каждого peer:

```text
peer_id

session_key_outgoing

session_key_incoming

session_nonce

secret_epoch

current_secret_exists

blocked_until
```

Именно session keys используются transport layer для шифрования payload.

---

# Stage 4. Payload Encryption

Шифруется весь payload пакета.

В частности:

* packet type
* subtype
* service payload
* внутренние структуры
* вложенные секции

Transport получает уже готовый зашифрованный payload.

Верхний уровень приложения не должен заниматься криптографией.

---

# Stage 5. Secret Change

Любая сторона может изменить собственный исходящий секрет.

Команда:

```text
secret <peer_id> <additional_secret_word> <block_time>
```

После получения команды партнёр возвращает session_nonce.

Новый секрет вычисляется:

```text
current_secret_AB =
HKDF(
    old_secret_AB,
    "noo" + additional_secret_word,
    node_id_A,
    node_id_B,
    session_nonce,
    secret_epoch
)
```

При первой смене

```text
old_secret_AB =
initial_secret_AB
```

Во всех последующих

```text
old_secret_AB =
current_secret_AB
```

Полученный current_secret записывается в файл.

Именно на этом этапе появляется физическая запись секрета.

---

# Stage 6. Independent Direction

Смена секрета всегда относится только к одному направлению передачи.

Если A меняет секрет,

это никак не изменяет секрет направления

```text
B > A
```

Каждая сторона самостоятельно управляет своими исходящими секретами.

Это является принципом архитектуры Nodes.

---

# Stage 7. Secret Recovery

Если current_secret потерян,

ноде запрещается прекращать обмен.

Она автоматически возвращается к вычислению

```text
initial_secret
```

Партнёр сначала пытается расшифровать current_secret.

Если не удалось —

пытается initial_secret.

После успешной работы канал продолжает существовать.

Таким образом достигается одновременно:

* непрерывность;
* восстановимость;
* совместимость.

Каждый подобный случай рекомендуется журналировать как

```text
SECURITY_FALLBACK
```

---

# Stage 8. Secret Block

Команда

```text
secret <peer_id> <block_time>
```

означает

не менять секрет,

а только запретить его изменение до

```text
now + block_time
```

Получатель сохраняет

```text
blocked_until
```

и возвращает ACK.

---

# Stage 9. Dual Meaning

Если

```text
additional_secret_word
```

совпадает с предыдущим сохранённым словом,

то команда

```text
secret
```

трактуется как

"не менять секрет"

а только установить блокировку изменения.

Таким образом одна команда имеет два естественных режима:

* сменить секрет;
* временно запретить смену секрета.

---

# Stage 10. Storage

Для каждого peer рекомендуется хранить:

```text
peer_id

current_secret

secret_epoch

blocked_until

last_secret_word_hash
```

При необходимости допускается хранить само слово,

однако предпочтительно хранить только его криптографический хэш.

---

# Stage 11. Order of Development

Реализовывать строго в следующем порядке.

1. Initial Secrets.

2. Session Keys.

3. RouteManager session storage.

4. Payload encryption.

5. Secret change.

6. Secret file lookup during handshake.

7. Automatic fallback to initial_secret.

8. Secret block.

9. Secret block detection by repeated additional_secret_word.

Никакие последующие этапы не должны реализовываться раньше предыдущих.

---

# Architectural Principles

1. Нода никогда не должна потерять возможность восстановить связь.

2. Исходный bootstrap-секрет вечен и всегда вычислим.

3. Реальная приватность возникает только после добровольной смены секрета.

4. Сессионные ключи должны регулярно обновляться.

5. Каждое направление передачи независимо.

6. Потеря локального файла не должна разрушать сеть.

7. Криптография должна быть максимально прозрачной для транспортного уровня и не менять существующую архитектуру Nodes.
