## Задание 2 - группа консьюмеров
1. Создайте с двумя партициями;
2. Запишите несколько сообщений в топик, так, чтобы сообщения попали в разные партиции (подумайте как этого можно добиться);
3. Запустите первый консьюмер в группе my-group. Оставьте этот терминал открытым;
4. В другом терминале запустите второй консьюмер в той же группе my-group. Каждый консьюмер получит сообщения из соответствующих партиций;
5. Отправьте еще одно или несколько сообщений и наблюдайте в каком терминале (консьюмере) появится это сообщение;
6. Проверьте статус группы консьюмеров;
7. Остановите консьюмеров, удалите топик;

1. Запуск redpanda (выполнить в директории с docker-compose.yml):
docker-compose up -d

2. Проверка:
docker ps

3. Создание топика с партициями:
rpk topic create group-topic --partitions 2 --brokers localhost:9092

результат:
TOPIC        STATUS
group-topic  OK

4. Вывод список топиков: 
rpk topic list --brokers localhost:9092

результат:
NAME         PARTITIONS  REPLICAS
group-topic  2           1

6. Записть нескольких сообщений в топик, так чтобы они попали в разные партиции (указываем разные ключи или не указываем ключи тем самым даем брокеру распределить сообщения самостоятельно):
echo "Hello, Redpanda" | rpk topic produce group-topic --brokers localhost:9092
echo "Hello, Kafka" | rpk topic produce group-topic --brokers localhost:9092

результат:
Produced to partition 0 at offset 0 with timestamp 1758452955639.
Produced to partition 0 at offset 1 with timestamp 1758454739219.

7. Чтение сообщения из топика (в отдельном терминале):
rpk topic consume group-topic --group my-group --brokers localhost:9092

результат:
Консьюмер вычитал все сообщения из топика.

8. Чтение сообщения вторым консюьмером из топика (в отдельном терминале):
rpk topic consume group-topic --group my-group --brokers localhost:9092

9. Записать несколько ОДИНАКОВЫХ сообщений в топик, наблюдать что сообщения вычитываются поочередно двумя косьюмерами:
echo "Hello, group-topic!" | rpk topic produce group-topic --brokers localhost:9092

результат:
сообщения вычитываются поочередно разными консьюмерами.

10. Записать несколько ОДИНАКОВЫХ сообщений в топик, но с различными ключами, наблюдать что сообщения вычитываются поочередно двумя консьюмерами:
echo "Hello, Kafka2" | rpk topic produce group-topic --key key1 --brokers localhost:9092
echo "Hello, Kafka2" | rpk topic produce group-topic --key key2 --brokers localhost:9092

результат:
сообщения вычитываются поочередно разными консьюмерами.

11. Записать несколько сообщений в топик, но с одинаковыми ключами, наблюдать что сообщения вычитываются одним консьюмером:
echo "Hello, Kafka2" | rpk topic produce group-topic --key key1 --brokers localhost:9092
echo "Hello, Kafka2" | rpk topic produce group-topic --key key1 --brokers localhost:9092

результат:
сообщения вычитываются одним консьюмером.

12. Проверка статуса консьюмеров:
rpk group describe my-group

результат:
GROUP                  my-group
COORDINATOR-NODE       0
COORDINATOR-PARTITION  __consumer_offsets/2
STATE                  Stable
BALANCER               cooperative-sticky
MEMBERS                2
TOTAL-LAG              0

TOPIC        PARTITION  CURRENT-OFFSET  LOG-START-OFFSET  LOG-END-OFFSET  LAG   MEMBER-ID                                 CLIENT-ID  HOST
group-topic  0          7               0                 7               0     rpk-4771078b-bd0c-4403-bd3f-01088ca9d92d  rpk        172.21.0.1
group-topic  1          4               0                 4               0     rpk-6f09b0f3-4aa7-4451-a10e-cce1d3f0eb43  rpk        172.21.0.1


13. Остановка консьюмеров, удаление группы и топиков:
ctrl + c - в терминалах с консьюмерами.
rpk topic delete group-topic --brokers localhost:9092
rpk group delete my-group --brokers localhost:9092

резкльтат:
Консьюмеры остановлены, топик и группа удалены.
