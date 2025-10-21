# Arduino → AWS IoT Core → DynamoDB Integration

This guide walks you through connecting your Arduino (or any IoT device) to AWS using **AWS IoT Core** and storing button press events in **DynamoDB**.

You’ll:
- Securely tunnel your device connection through AWS IoT
- Create a DynamoDB table for data storage
- Configure an IAM Role that lets AWS IoT Core write to DynamoDB
- Create an IoT Rule that listens to MQTT messages and stores them automatically

---

## Prerequisites

Before starting, make sure you have:
- An AWS account with administrative permissions  
- AWS CLI installed and configured (`aws configure`)  
- A working AWS IoT Tunnel / Device connection  
- Your IoT device or Python gateway publishing MQTT messages to a topic (e.g. `arduino/buttons`)  

---

## Step 1 — Create a DynamoDB Table

We’ll create a DynamoDB table named `arduino-button` that stores each button press event from your device.

### Command:
```bash
aws dynamodb create-table \
  --table-name arduino-button \
  --attribute-definitions AttributeName=uid,AttributeType=S \
  --key-schema AttributeName=uid,KeyType=HASH \
  --provisioned-throughput ReadCapacityUnits=5,WriteCapacityUnits=5 \
  --region us-east-1
````

### Purpose:

This table stores button press data.
We define `uid` as the **partition key** (string type) so every entry has a unique identifier.

Each IoT message will insert an item like:

```json
{
  "uid": "unique-id",
  "button": "BTN1",
  "state": "pressed",
  "event_time": "2025-10-20T01:42:33Z"
}
```

---

## Step 2 — Create an IAM Role for AWS IoT Core

AWS IoT Core cannot directly write to DynamoDB.
To enable this, we’ll create an **IAM Role** that the IoT service can temporarily assume when executing an IoT Rule.

### 2.1 Create a Custom Trust Policy

In the AWS Console:

**IAM → Roles → Create Role → Custom trust policy**, then paste:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "iot.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

This allows AWS IoT Core (`iot.amazonaws.com`) to assume this role.

---

### 2.2 Attach Permission Policy

Next, create a new inline policy to give the role access to DynamoDB.

**Policy JSON:**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:PutItem",
        "dynamodb:UpdateItem"
      ],
      "Resource": "arn:aws:dynamodb:us-east-1:YOUR_ACCOUNT_ID:table/arduino-button"
    }
  ]
}
```

Replace `YOUR_ACCOUNT_ID` with your actual AWS account ID.

Name the policy something like:
`IoTRuleDynamoDBPolicy`

Now, attach both the **trust policy** and **permission policy** to the same role (for example, `IoT_DynamoDBAccessRole`).

---

## Step 3 — Create the AWS IoT Rule

The IoT Rule listens to incoming MQTT messages and defines what AWS IoT should do when messages arrive.

### Steps:

1. Go to **AWS IoT Core → Message routing → Rules → Create rule**
2. Enter a name (e.g. `StoreButtonPress`)
3. In the **Rule query statement**, paste:

```sql
SELECT button, state, timestamp() AS event_time, uuid() AS uid
FROM 'arduino/buttons'
```

4. Under **Set one or more actions**, choose:
   **→ “Insert a record into a DynamoDB table”**

5. Select:

   * **Table name:** `arduino-button`
   * **Role ARN:** the IAM Role you created earlier (`IoT_DynamoDBAccessRole`)

6. Create the rule.

---

## How It Works

1. Your Arduino (or Python gateway) publishes a JSON message:

   ```json
   { "button": "BTN1", "state": "pressed" }
   ```
2. AWS IoT Core receives it on topic `arduino/buttons`.
3. The IoT Rule runs your SQL statement:

   * Extracts `button` and `state`
   * Adds a generated `uid` and `event_time`
4. The rule assumes the IAM Role and writes the item to DynamoDB.

---

## Important Note About “SQL” in AWS IoT

Although the syntax looks like SQL, **it’s not querying a database**.
AWS IoT Core uses an **SQL-like syntax** to *filter and transform MQTT messages* before sending them to other AWS services.

The actual DynamoDB write happens **after** the rule executes, via the permissions granted by your IAM Role.

Reference: [AWS IoT SQL Reference](https://docs.aws.amazon.com/iot/latest/developerguide/iot-sql-reference.html)

---

## Example DynamoDB Item

After everything is connected, you should see new records in DynamoDB that look like:

| uid (PK)   | button | state   | event_time           |
| ---------- | ------ | ------- | -------------------- |
| 1b2c3d4e5f | BTN1   | pressed | 2025-10-20T01:42:33Z |

---

## Testing

You can test your IoT Rule with the **MQTT test client** in AWS IoT Core:

1. Go to **AWS IoT Core → MQTT test client**
2. Subscribe to topic: `arduino/buttons`
3. Publish a test message:

   ```json
   { "button": "BTN1", "state": "pressed" }
   ```
4. Check your DynamoDB table — a new item should appear!

---

## Troubleshooting

| Problem                           | Likely Cause                                      | Fix                                              |
| --------------------------------- | ------------------------------------------------- | ------------------------------------------------ |
| No data in DynamoDB               | IoT Rule not triggered or IAM permissions missing | Check IoT logs, verify topic matches             |
| “AccessDenied” in CloudWatch logs | Role not attached or wrong ARN                    | Ensure correct IAM Role in IoT Rule              |
| SQL fields empty                  | Incoming payload not valid JSON                   | Ensure device sends JSON-formatted MQTT messages |

---

## References

* [AWS IoT SQL Reference](https://docs.aws.amazon.com/iot/latest/developerguide/iot-sql-reference.html)
* [AWS IoT Create Rule Docs](https://docs.aws.amazon.com/iot/latest/developerguide/iot-create-rule.html)
* [AWS DynamoDB CLI Reference](https://docs.aws.amazon.com/cli/latest/reference/dynamodb/index.html)
* [Designing MQTT Topics - AWS IoT Whitepaper](https://docs.aws.amazon.com/whitepapers/latest/designing-mqtt-topics-aws-iot-core/best-practices-for-using-mqtt-topics-in-the-aws-iot-rules-engine.html)

---

### Author’s Note

Yes — DynamoDB isn’t a relational database, so true SQL doesn’t apply.
However, AWS IoT uses SQL-like syntax as a **filtering language** to describe how to extract or transform MQTT messages before routing them elsewhere.

---

**End Result:**
Every time your Arduino sends a button press message → AWS IoT Core parses it → and stores it in DynamoDB automatically.
