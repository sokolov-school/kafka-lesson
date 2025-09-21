## Задание 1 - чтение/запись/удаление

1. Создайте топик;
2. Запишите и прочитайте из топика сообщение;
3. Выведите информацию о всех топиках;
4. Выведите детальную информацию о созданном топике;
5. Удалите топик.

1. Запуск redpanda (выполнить в директории с docker-compose.yml):
docker-compose up -d

2. Проверка:
docker ps

3. Создание топика:
rpk topic create test-topic --brokers localhost:9092

результат: 
TOPIC       STATUS
test-topic  TOPIC_ALREADY_EXISTS: The topic has already been created

4. Вывод список топиков: 
rpk topic list --brokers localhost:9092

результат:
NAME          PARTITIONS  REPLICAS
test-topic    1           1

5. Вывод детальной информации о созданном топике:
rpk topic describe test-topic --brokers localhost:9092

результат:
SUMMARY
=======
NAME        test-topic
PARTITIONS  1
REPLICAS    1

CONFIGS
=======
KEY                                   VALUE          SOURCE
cleanup.policy                        delete         DEFAULT_CONFIG
compression.type                      producer       DEFAULT_CONFIG
delete.retention.ms                   -1             DEFAULT_CONFIG
flush.bytes                           6262144         DEFAULT_CONFIG
flush.ms                              100            DEFAULT_CONFIG
initial.retention.local.target.bytes  -1             DEFAULT_CONFIG
initial.retention.local.target.ms     -1             DEFAULT_CONFIG
max.compaction.lag.ms                 9223372036854  DEFAULT_CONFIG
max.message.bytes                     1048576        DEFAULT_CONFIG
message.timestamp.type                CreateTime     DEFAULT_CONFIG
min.cleanable.dirty.ratio             0.2            DEFAULT_CONFIG
min.compaction.lag.ms                 0              DEFAULT_CONFIG
redpanda.iceberg.mode                 disabled       DEFAULT_CONFIG
redpanda.leaders.preference           none           DEFAULT_CONFIG
redpanda.remote.allowgaps             false          DEFAULT_CONFIG
redpanda.remote.delete                true           DEFAULT_CONFIG
redpanda.remote.read                  false          DEFAULT_CONFIG
redpanda.remote.write                 false          DEFAULT_CONFIG
retention.bytes                       -1             DEFAULT_CONFIG
retention.local.target.bytes          -1             DEFAULT_CONFIG
retention.local.target.ms             86400000       DEFAULT_CONFIG
retention.ms                          604800000      DEFAULT_CONFIG
segment.bytes                         134217728      DEFAULT_CONFIG
segment.ms                            1209600000     DEFAULT_CONFIG
write.caching                         true           DEFAULT_CONFIG

6. Записть сообщения в топик:
echo "Hello, Redpanda" | rpk topic produce test-topic --brokers localhost:9092

результат:
Produced to partition 0 at offset 0 with timestamp 1758452955639.

7. Чтение сообщения из топика:
rpk topic consume test-topic --brokers localhost:9092

результат:
{
  "topic": "test-topic",
  "key": "my-key",
  "value": "Hello, Redpanda",
  "timestamp": 1758452955639,
  "partition": 0,
  "offset": 0
}

8. Остановить процесс чтения топика:
ctrl + c

результат:
Чтение из топика преравно. в терминале возможно вводить новые команды.

9. Удалить топик:
rpk topic delete test-topic --brokers localhost:9092

результат:
TOPIC       STATUS
test-topic  OK

10. Вывести список топиков:
rpk topic list --brokers localhost:9092

результат:
пустой список
