# Kafka Experiment with Docker

โปรเจคนี้เป็นการทดลองใช้งาน Apache Kafka ด้วย Docker สำหรับการส่งและรับข้อความ

## ไฟล์ในโปรเจค

```
├── docker-compose.yml  # การตั้งค่า Docker containers
├── producer.js         # ส่งข้อความไปยัง Kafka
├── consumer.js         # รับข้อความจาก Kafka
├── package.json        # Dependencies ของ Node.js
└── README.md          # ไฟล์นี้
```

## การตั้งค่า Docker Compose

ไฟล์ `docker-compose.yml` ประกอบด้วย 2 services:

### 1. Zookeeper
```yaml
zookeeper:
  image: confluentinc/cp-zookeeper:7.4.0
  environment:
    ZOOKEEPER_CLIENT_PORT: 2181
    ZOOKEEPER_TICK_TIME: 2000
  ports:
    - "2181:2181"
```
- **หน้าที่**: จัดการ metadata และ coordination ของ Kafka cluster
- **Port**: 2181 (port มาตรฐานของ Zookeeper)
- **ZOOKEEPER_CLIENT_PORT**: port สำหรับ client connections
- **ZOOKEEPER_TICK_TIME**: เวลาพื้นฐานในการตรวจสอบ heartbeat (milliseconds)

### 2. Kafka
```yaml
kafka:
  image: confluentinc/cp-kafka:7.4.0
  depends_on:
    - zookeeper
  ports:
    - "9092:9092"
  environment:
    KAFKA_BROKER_ID: 1
    KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
    KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092
    KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: PLAINTEXT:PLAINTEXT
    KAFKA_INTER_BROKER_LISTENER_NAME: PLAINTEXT
    KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
    KAFKA_AUTO_CREATE_TOPICS_ENABLE: 'true'
```

**อธิบาย Environment Variables:**

- **KAFKA_BROKER_ID**: ID เฉพาะของ Kafka broker (ในกรณีมี broker หลายตัว)
- **KAFKA_ZOOKEEPER_CONNECT**: ที่อยู่ของ Zookeeper ที่ Kafka จะเชื่อมต่อ
- **KAFKA_ADVERTISED_LISTENERS**: URL ที่ client จะใช้เชื่อมต่อ Kafka
- **KAFKA_LISTENER_SECURITY_PROTOCOL_MAP**: การ mapping ระหว่าง listener กับ protocol
- **KAFKA_INTER_BROKER_LISTENER_NAME**: protocol สำหรับการสื่อสารระหว่าง broker
- **KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR**: จำนวน replica ของ offset topic (ตั้งเป็น 1 สำหรับ development)
- **KAFKA_AUTO_CREATE_TOPICS_ENABLE**: อนุญาตให้สร้าง topic อัตโนมัติเมื่อมี producer/consumer ใช้งาน

## วิธีการใช้งาน

### 1. เริ่มต้น Kafka และ Zookeeper
```bash
docker-compose up -d
```
- `-d` หมายถึงรันในโหมด detached (background)

### 2. ตรวจสอบสถานะ containers
```bash
docker-compose ps
```

### 3. ดู logs ของ Kafka
```bash
docker-compose logs kafka
```

### 4. ดู logs แบบ real-time
```bash
docker-compose logs -f kafka
```

### 5. เข้าไปใน Kafka container
```bash
docker-compose exec kafka bash
```

### 6. หยุดการทำงาน
```bash
docker-compose down
```

### 7. หยุดและลบ volumes (ข้อมูลจะหายหมด)
```bash
docker-compose down -v
```

## การรัน Application

### ติดตั้ง dependencies
```bash
npm install
```

### รัน Producer (ส่งข้อความ)
```bash
node producer.js
```

### รัน Consumer (รับข้อความ)
```bash
node consumer.js
```

## การ Troubleshooting

### ปัญหาที่พบบ่อย:

1. **Connection refused**: 
   - ตรวจสอบว่า Docker containers ทำงานอยู่: `docker-compose ps`
   - รอให้ Kafka เริ่มทำงานเสร็จ (ประมาณ 30 วินาที)

2. **Topic ไม่พบ**:
   - เปิด `KAFKA_AUTO_CREATE_TOPICS_ENABLE: 'true'` (เปิดอยู่แล้ว)

3. **การสร้าง topic ด้วยตนเอง**:
   ```bash
   docker-compose exec kafka kafka-topics --create \
     --topic test-topic \
     --bootstrap-server localhost:9092 \
     --replication-factor 1 \
     --partitions 1
   ```

4. **ดู topic ทั้งหมด**:
   ```bash
   docker-compose exec kafka kafka-topics --list \
     --bootstrap-server localhost:9092
   ```

5. **ดูข้อความใน topic**:
   ```bash
   docker-compose exec kafka kafka-console-consumer \
     --topic test-topic \
     --from-beginning \
     --bootstrap-server localhost:9092
   ```

## ข้อดีของการใช้ Docker

1. **ติดตั้งง่าย**: ไม่ต้องติดตั้ง Java, Kafka, Zookeeper ในเครื่อง
2. **แยกส่วน**: ไม่กระทบกับระบบหลัก
3. **จัดการง่าย**: เปิด/ปิด ได้ทันที
4. **Consistent**: ทำงานเหมือนกันในทุกเครื่อง
5. **Clean up**: ลบได้หมดเมื่อไม่ใช้แล้ว

## Network และ Port

- **Zookeeper**: `localhost:2181`
- **Kafka**: `localhost:9092`
- **Docker network**: `kafka_default` (สร้างอัตโนมัติ)

## การ Scale Up

หากต้องการเพิ่ม Kafka brokers:

```yaml
kafka-2:
  image: confluentinc/cp-kafka:7.4.0
  depends_on:
    - zookeeper
  ports:
    - "9093:9093"
  environment:
    KAFKA_BROKER_ID: 2
    KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
    KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9093
    # ... ตั้งค่าเพิ่มเติม
```

---

**หมายเหตุ**: โปรเจคนี้เหมาะสำหรับการ development และทดลอง ไม่ควรใช้ใน production โดยตรง