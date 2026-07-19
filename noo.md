# Статус

Обязательный.

# Назначение

Настоящий документ определяет правила построения стандарта NOO.

Все остальные документы NOO должны соответствовать данному документу.

Документы NOO являются единственным источником истины при разработке совместимых реализаций сети Nodes.

Исходный код любой реализации не является частью стандарта.

Если реализация противоречит спецификации NOO, ошибочной считается реализация.

# Цель

Стандарт предназначен для создания независимых реализаций сети Nodes на любых языках программирования и любых вычислительных платформах.

Документ должен быть достаточен для реализации механизма без обращения к существующему исходному коду.

Каждый документ NOO описывает только один механизм.

Каждый механизм имеет только одну спецификацию.

Документы являются атомарными.

Запрещается описывать несколько независимых механизмов в одном документе.

Документ обязан отвечать только на один вопрос.

Например:

Что такое HELLO?

Когда отправляется HELLO?

Что должна сделать нода после получения HELLO?

Что запрещено делать после получения HELLO?

Все остальные вопросы должны быть вынесены в отдельные документы.

Структура документа

Каждый документ обязан содержать разделы:

Статус

Назначение

Термины

Предпосылки

Описание механизма

Последовательность работы

Инварианты

Обязательное поведение

Недопустимое поведение

Связанные документы

История изменений

Документ не содержит реализации.

Документ не содержит ссылок на исходный код.

Документ не зависит от языка программирования.

# Критерий качества

Если разработчик, ранее не видевший исходный код проекта, способен реализовать механизм исключительно по документу NOO и его реализация совместима с остальными нодами сети, документ считается завершённым.


I. Философия
Network
Nodes
Node
Identity
Trust
Reputation
Artifact
Knowledge
Transaction
Event
Log
History
Truth
Role
Service
II. Жизненный цикл
Startup
Shutdown
Initialization
Configuration
First Start
Repeated Start
Recovery
Restart
Background Service
Foreground Service
III. Идентичность
NodeID
Identity
Node Name
Role
Slave
Master
Bootstrap
Version
Platform
Architecture
Binary
Artifact Hash
Artifact Version
IV. Файловая структура
Node Directory

config

logs

museum

mail

services

cache

identity.dat

bootstrap.dat

peers.dat

softpeers.dat

artifact.dat

settings.json
V. Логирование
Log Entry
Timestamp
Transaction
Event
Severity
Source
Destination
Packet Log
Transport Log
Identity Log
VI. Пакет
Packet
Packet Header
Packet Body
Packet Category
Packet Type
Packet Version
Packet ID
Sender
Receiver
TTL
Payload
Checksum
Signature
Serialization
Deserialization
VII. Transport
Transport

TCP

Socket

Listener

Outgoing Connection

Incoming Connection

Connection Cache

Reply Packet

Send Packet

Reply Route

Runtime Route

Hard Route

Soft Route

Bootstrap Route

Route Lifetime

Route Update

Route Remove

Timeout

Retry

ACK

Duplicate

Packet Queue

Worker Thread
VIII. Discovery
Discovery

LAN Discovery

Bluetooth Discovery

Seed

Seed Server

Seed Page

Seed JSON

Bootstrap Discovery

Interest

HELLO

PEERS

Bootstrap Request

Bootstrap Response
IX. Маршрутизация
RouteManager

Runtime Table

Hard Table

Soft Table

Bootstrap Table

Route Score

Route Expiration

Reply Path

Connection Reuse
X. Почта
Mail

Message

Inbox

Outbox

Sent

Draft

Receipt

Retry

Attempts

Last Attempt

Delivery

Attachment
XI. Relay
Relay

Relay Request

Relay Accept

Relay Reject

Relay Session

Relay ID

Relay Open

Relay Data

Relay Close

Exit Node

Tunnel

Tunnel Permission
XII. Museum
Artifact

Museum

Package

Package Info

Package Fetch

Package Announce

Package Exists

Binary Store

Binary Request
XIII. Пользователь
User

Profile

Contact

Chat

Conversation

Notification

Status

Presence
XIV. GUI
NodeController

Desktop UI

Android UI

CLI

Programs

Services

Status Bar

Settings

Log Viewer
XV. Безопасность
Permission

Encryption

Public Key

Private Key

Signature

Verification

Transparency

Trust Level

Blacklist

Whitelist
XVI. Репутация
Observation

Evidence

Opinion

Reputation

Confidence

Recommendation

Neural Analysis
XVII. Будущее
Marketplace

AI Agent

Voice

Video

File Transfer

Streaming

Distributed Storage

Distributed Search

Plugin

Module
А теперь самое интересное.

Мне кажется, этот список ещё не самый главный.

Есть ещё один список, который мы вообще не обсуждали.

Не существительные.

А глаголы.

Например.

Create
Load
Save
Connect
Disconnect
Discover
Reply
Send
Receive
Retry
Accept
Reject
Forward
Store
Fetch
Announce
Log
Verify
Trust
Sign
Encrypt
Decrypt
Broadcast
Observe
Recommend

