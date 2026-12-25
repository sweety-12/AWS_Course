# AWS Lambda — Notes

---

## ⚡ 1. What is AWS Lambda?

> **AWS Lambda lets you run code without thinking about servers.**
>
> It is a **serverless computing service** that runs your code **in response to events**, **without managing servers**. You just **upload your code**, and AWS automatically handles the rest, **scaling as needed** and **only charging for the time your code runs**.

You pay only for the **compute time you consume**. There is **no charge when your code is not running**. With Lambda you can run code for virtually any type of application or backend service, with **zero administration**.

> **💡 Real-Life Example 1 (Taxi vs own car):**  
> - **EC2** = buying a **car**. You pay for it (and its parking, insurance, servicing) whether you drive it or not.  
> - **Lambda** = booking a **cab**. It comes **when you call**, you pay **only for the ride**, and you never worry about maintenance.

> **💡 Real-Life Example 2 (Motion-sensor light):**  
> A motion-sensor light stays **off and uses no electricity** until someone walks past (the **event**). It then switches on instantly (your **code runs**), and switches off again when the job is done. Lambda works the same way: **event → run → stop**.

### What does "Serverless" Really Mean?

Servers still exist, but **AWS manages them**. You don't:
- choose or patch an operating system,
- install runtime software,
- set up scaling or load balancers,
- pay for idle servers.

---

## 🔄 2. How Lambda Works (Simple Flow)

```text
   EVENT happens                 Lambda function runs               RESULT
 (something triggers)            (your code, managed by AWS)
 +------------------+           +-----------------------+        +-----------------------+
 | File uploaded    |           |                       |        | Save to DB / S3       |
 | to S3            | --------> |   def handler(event,  | -----> | Send email / SMS      |
 | API request      |           |       context): ...   |        | Return API response   |
 | Schedule (timer) |           |                       |        | Call another service  |
 | DB change        |           +-----------------------+        +-----------------------+
 +------------------+            AWS creates the environment,
                                 runs the code, scales, and
                                 shuts it down afterwards
```

### Building Blocks of Lambda

| Term | Meaning | Real-Life Example |
| :--- | :--- | :--- |
| **Function** | Your piece of code plus its settings | A trained staff member who does one specific job |
| **Trigger (event source)** | What starts the function (S3 upload, API call, schedule...) | The doorbell that calls the staff member |
| **Event** | The data passed to your function describing what happened | The note saying "a parcel arrived: size, sender" |
| **Handler** | The entry-point function in your code that Lambda calls | The staff member's first action when the bell rings |
| **Runtime** | The language environment (Python, Node.js, Java...) | The language the staff member speaks |
| **Execution role (IAM)** | Permissions the function has (e.g., read S3, write DynamoDB) | The staff ID card that decides which rooms they can enter |
| **Logs** | Output goes automatically to **CloudWatch Logs** | The staff member's diary |

---

## ⭐ 3. Key Features of Lambda

### 3.1 Event-Driven Execution

> Lambda is an **event-driven service**: it runs your code in response to certain **triggers or events**. These events can come from many AWS services, such as:
> - **S3** (file uploads)
> - **DynamoDB** (database changes)
> - **API Gateway** (HTTP requests)
> - **CloudWatch** (scheduled events), etc.

| Trigger | When It Fires | Real-Life Example |
| :--- | :--- | :--- |
| **S3** | A file is uploaded/deleted | A user uploads a profile photo → Lambda creates a thumbnail |
| **DynamoDB** (Streams) | An item is added/changed/deleted | A new order is saved → Lambda sends a confirmation email |
| **API Gateway** | An HTTP request comes in | A mobile app calls `/login` → Lambda checks the user |
| **CloudWatch / EventBridge** | On a schedule (like a cron job) or on an event | Every night at 2 AM → Lambda cleans old data and sends a report |
| *Also:* **SNS, SQS, Kinesis** | A message/queue/stream record arrives | Payment message in a queue → Lambda processes it |

### 3.2 Automatic Scaling

> AWS Lambda **automatically scales** the execution of functions **in response to the number of incoming requests**. If **a thousand requests come in at the same time**, Lambda will handle them **in parallel**, making it highly scalable **without any configuration**.

```text
   1 request    -->  [ copy 1 ]
   5 requests   -->  [ copy 1 ][ copy 2 ][ copy 3 ][ copy 4 ][ copy 5 ]
   1000 requests --> 1000 copies running in parallel (no setup needed!)
   0 requests   -->  nothing running (and nothing to pay)
```

> **💡 Real-Life Example:**  
> A cloud kitchen gets 10 orders at lunch and 5,000 on New Year's Eve. With Lambda, a **new cook appears for every order automatically**, and disappears when the order is done. No hiring, no firing.

*(Note: AWS applies account-level concurrency limits, by default about 1,000 concurrent executions per Region, which can be increased by a request.)*

### 3.3 Pay-As-You-Go

> Lambda uses a **pay-as-you-go** model. You are billed based on the **number of function executions** and the **duration of each execution** (measured in **milliseconds**). It is cost-effective because you **only pay for the compute time you use**, and there is **no charge for idle time**.

You are charged for:
1. **Requests:** number of times your function is invoked
2. **Duration:** how long your code runs (in ms) × the **memory** you allocated (GB-seconds)

**Free tier (always free, per month):** about **1 million requests** and **400,000 GB-seconds** of compute. (Check current AWS pricing before relying on this.)

> **💡 Real-Life Example:**  
> Like a **prepaid electricity meter that charges per unit used**, with **no bill for the days you're away**. A small website that gets a few hundred requests per day may run on Lambda for **almost free**.

---

## 🧰 4. When to Use Lambda? (Use Cases)

| Use Case | How Lambda Helps | Real-Life Example |
| :--- | :--- | :--- |
| **Image processing** | Users upload images to your app. Lambda automatically **resizes, compresses, or applies filters** to each image as it's uploaded | Instagram-like app: every new photo gets a thumbnail and a compressed copy |
| **Data transformation** | Clean up or process data **before storing it** in a database | Converting CSV logs to JSON, removing bad rows, then saving to DynamoDB |
| **Real-time notifications** | When an event happens (like a **new user signing up**), trigger an **email, SMS or other notification** instantly | Welcome email right after registration; "order shipped" SMS |
| **Backend for APIs** | Lambda + API Gateway = serverless REST API | A to-do app's backend with no servers |
| **Scheduled tasks** | Run like a cron job with EventBridge | Daily report at 8 AM, deleting old files every week |
| **Automation** | Respond to AWS events | Auto-stopping dev EC2 instances at night to save money |

### Architecture Example (from the slide): S3 → Lambda → S3

```text
   File upload  -->  Source bucket  -->  File encrypt function  -->  Destination bucket
                      (Amazon S3)         (AWS Lambda)               (Amazon S3)
                                               ^
                                               |
                                       Permissions policy (IAM role)
                                  (allows reading source, writing destination)
```

A user uploads a file to the **source bucket**. S3 triggers the **Lambda function**, which processes the file (the slide's example: encrypts it) and saves the result to the **destination bucket**. The function's **permissions policy (IAM execution role)** controls which buckets it can touch.

> **💡 Real-Life Example:**  
> A company's HR portal: employees upload documents to a **drop box (source bucket)**. A robot clerk (**Lambda**) immediately picks up each file, processes it (encrypts, scans, renames) and places it in the **secure archive (destination bucket)**. Nobody has to run a server 24×7 just waiting for files.

---

## 💻 5. Languages Supported by Lambda

| Language / Runtime | Notes |
| :--- | :--- |
| **Node.js** (JavaScript) | Very popular for APIs and quick scripts |
| **Python** | Most popular for automation, data and AWS scripting (uses `boto3`) |
| **Java** | For enterprise code; benefits from SnapStart for faster starts |
| **C# (.NET Core)** | For .NET teams |
| **Ruby** | Ruby scripts |
| **Custom Runtime API** | Bring **any other language** (e.g., Go, Rust, PHP) by providing your own runtime |

You can also package your function as a **container image** (up to 10 GB) if you need bigger dependencies.

---

## 🏗️ 6. Anatomy of a Lambda Function and Its Settings

### The Handler (Python Example)

```python
def lambda_handler(event, context):
    # event   = data about what triggered the function (JSON turned into a dict)
    # context = info about the running function (request ID, time left, etc.)
    print("Received:", event)
    return {"statusCode": 200, "body": "Hello from Lambda!"}
```

### Important Settings

| Setting | What It Controls | Notes |
| :--- | :--- | :--- |
| **Memory** | RAM for the function (128 MB up to 10,240 MB) | **CPU power grows with memory**. More memory = faster but costs more per ms |
| **Timeout** | Max run time per invocation | Default **3 seconds**, maximum **15 minutes** |
| **Execution role** | IAM role with permissions | Always give the **least permissions** needed |
| **Environment variables** | Config values (bucket names, stage names) | Don't store secrets in plain text (use Secrets Manager / Parameter Store) |
| **Triggers** | What invokes the function | Added in the console (S3, API Gateway, EventBridge...) |
| **Layers** | Shared libraries/dependencies | Reuse code across functions |
| **Versions and Aliases** | Fixed snapshots (`v1`, `v2`) and labels (`prod`, `dev`) | Safe deployments and rollbacks |
| **Concurrency** | Max simultaneous executions | Reserve capacity or cap a function to protect other systems |
| **VPC (optional)** | Connect to private resources (e.g., RDS in a private subnet) | Needs subnets and security groups |

### Package Size Limits (Good to Know)

- **Zip upload:** up to **50 MB** (zipped), **250 MB** unzipped (including layers)
- **Container image:** up to **10 GB**
- **Temporary disk (`/tmp`):** 512 MB by default (can be raised)

---

## 🧪 7. Practical 1 — Create Your First Lambda Function ("Hello World")

### Steps

1. Go to **AWS Console → Lambda → Functions → Create function**.
2. Choose **Author from scratch**.
3. **Function name:** `hello-lambda`
4. **Runtime:** `Python` (latest available, e.g., Python 3.12/3.13)
5. **Architecture:** `x86_64` (default)
6. **Permissions:** leave **Create a new role with basic Lambda permissions** (this role allows writing logs to CloudWatch).
7. Click **Create function**.

### Write the Code

In the **Code** tab, replace the code with:

```python
def lambda_handler(event, context):
    name = event.get("name", "World")
    message = f"Hello, {name}! Greetings from AWS Lambda."
    print(message)          # goes to CloudWatch Logs
    return {"statusCode": 200, "body": message}
```

Click **Deploy** (important! Your changes are not live until you deploy).

### Test It

1. Click **Test** → **Create new test event**.
2. **Event name:** `my-test`. Event JSON:

```json
{ "name": "Raju" }
```

3. **Save** → **Test**.
4. You will see **Execution result: succeeded**, and the response `Hello, Raju! Greetings from AWS Lambda.` ✅.
5. Look at the details: **Duration** (ms), **Billed duration**, **Memory size** and **Max memory used**. This is exactly what you are billed for.

### View the Logs

- **Monitor** tab → **View CloudWatch logs** → open the latest **log stream** to see your `print()` output.

### Try Changing Settings

- **Configuration → General configuration → Edit:** change **Memory** (e.g., 256 MB) and **Timeout** (e.g., 10 sec). Run the test again and compare the duration.

---

## 🧪 8. Practical 2 — S3 → Lambda → S3 (Process Files Automatically)

This is the architecture from the slide: upload a file to a **source bucket**, Lambda processes it and saves the result in a **destination bucket**.

> The slide's example function *encrypts* the file. To keep the practical simple, we will **convert the text to UPPERCASE**. The wiring (trigger, permissions, buckets) is identical, so you can replace the processing logic with encryption, resizing, etc. later.

### The Plan

```text
 [1] Create 2 buckets  -->  [2] Create Lambda + IAM permissions  -->  [3] Add S3 trigger
                                                                            |
 [6] Check logs <--  [5] Check destination bucket  <--  [4] Upload a .txt file to source
```

### Step A — Create Two S3 Buckets (same Region)

1. `yourname-lambda-source` and `yourname-lambda-dest` (names must be globally unique).
2. Keep **Block all public access** ON.

> ⚠️ **Always use two different buckets.** If a function writes its output into the **same bucket that triggers it**, it will trigger itself again and again (an **infinite loop** that can cost money).

### Step B — Create the Lambda Function

1. Lambda → **Create function** → **Author from scratch**
2. **Name:** `s3-file-processor`, **Runtime:** Python, **Role:** create a new role with basic Lambda permissions.
3. Create function.

### Step C — Give the Function Permissions (Execution Role)

1. Lambda function → **Configuration → Permissions →** click the **role name** (opens IAM).
2. **Add permissions → Create inline policy → JSON**, paste (replace bucket names):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::yourname-lambda-source/*"
    },
    {
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::yourname-lambda-dest/*"
    }
  ]
}
```

3. Name it `s3-process-policy` → **Create policy**.

> This is the **"Permissions policy"** box in the slide diagram: the function can **read** from the source and **write** to the destination, and nothing else (**least privilege**).

### Step D — Add the Code

In the Lambda **Code** tab:

```python
import os
import urllib.parse
import boto3

s3 = boto3.client("s3")
DEST_BUCKET = os.environ["DEST_BUCKET"]

def lambda_handler(event, context):
    for record in event["Records"]:
        source_bucket = record["s3"]["bucket"]["name"]
        key = urllib.parse.unquote_plus(record["s3"]["object"]["key"])

        # 1. Read the uploaded file
        obj = s3.get_object(Bucket=source_bucket, Key=key)
        text = obj["Body"].read().decode("utf-8")

        # 2. Process it (here: convert to UPPERCASE)
        result = text.upper()

        # 3. Save to the destination bucket
        s3.put_object(Bucket=DEST_BUCKET, Key=f"processed-{key}", Body=result.encode("utf-8"))
        print(f"Processed {key} from {source_bucket} -> {DEST_BUCKET}")

    return {"status": "done"}
```

Click **Deploy**.

### Step E — Set the Environment Variable and Timeout

1. **Configuration → Environment variables → Edit → Add:** Key `DEST_BUCKET`, Value `yourname-lambda-dest` → **Save**.
2. **Configuration → General configuration → Edit:** Timeout = `30` sec → **Save**.

### Step F — Add the S3 Trigger

1. In the function overview click **Add trigger**.
2. Select **S3**.
3. **Bucket:** `yourname-lambda-source`.
4. **Event types:** *All object create events*.
5. **Suffix (optional):** `.txt` (only process text files).
6. Tick the acknowledgement about recursive invocation → **Add**.

### Step G — Test

1. Create a file `hello.txt` with the content `hello from the cloud`.
2. Upload it to the **source bucket**.
3. After a few seconds, open the **destination bucket**. You will see `processed-hello.txt` containing `HELLO FROM THE CLOUD` ✅.
4. **Troubleshooting:** **Monitor → View CloudWatch logs**. If you see `AccessDenied`, recheck the IAM policy. If you see `KeyError: DEST_BUCKET`, recheck the environment variable.

### Clean Up

Delete the Lambda function, its IAM role/policy, empty and delete both buckets, and delete the CloudWatch log group (`/aws/lambda/s3-file-processor`).

---

## 🧪 9. Practical 3 — Other Triggers (HTTP and Schedule)

### 9.1 Call Lambda Over HTTP using a Function URL (Simplest)

1. Open `hello-lambda` → replace the code and **Deploy**:

```python
def lambda_handler(event, context):
    params = event.get("queryStringParameters") or {}
    name = params.get("name", "World")
    return {
        "statusCode": 200,
        "headers": {"Content-Type": "text/plain"},
        "body": f"Hello, {name}! This response came from Lambda."
    }
```

2. **Configuration → Function URL → Create function URL**.
3. **Auth type:** `NONE` (public, for practice only) → **Save**.
4. Open the URL in a browser: `https://<id>.lambda-url.<region>.on.aws/?name=Raju` → you see `Hello, Raju! ...` ✅.

> ⚠️ `NONE` means **anyone on the internet** can call it. Delete the URL after the practical, or use `AWS_IAM` authentication.

**In real projects**, use **Amazon API Gateway** in front of Lambda to get proper REST APIs (routes like `GET /users`, authentication, throttling, API keys): *Add trigger → API Gateway → Create an API → HTTP API*.

```text
   Mobile/Web app --HTTPS--> API Gateway --> Lambda --> DynamoDB / RDS
```

### 9.2 Run Lambda on a Schedule (like cron) using EventBridge

1. Open the function → **Add trigger → EventBridge (CloudWatch Events)**.
2. **Create a new rule** → Rule name `every-5-minutes`.
3. **Rule type:** Schedule expression → `rate(5 minutes)`.
   (For a fixed time, e.g., daily at 2:00 AM UTC: `cron(0 2 * * ? *)`.)
4. **Add**.
5. Wait 5-10 minutes, then check **Monitor → CloudWatch logs**. You'll see a new invocation every 5 minutes ✅.
6. **Delete/disable the rule** afterwards, or it keeps running forever.

> **💡 Real-Life Example:**  
> A **school app** that automatically sends "fees due" reminders on the 1st of every month at 9 AM, with no server running the other 29 days.

---

## ⚠️ 10. Lambda Limitations

| Limitation | Explanation | Real-Life Example |
| :--- | :--- | :--- |
| **Execution time limit** | A function can run for a **maximum of 15 minutes**. For longer tasks, Lambda may not be the best choice | A cab booked only for **short trips**. For an overnight journey, you need your own vehicle |
| **Stateless** | Functions **don't keep state between invocations**, so they're best for tasks that don't need long-term memory. Store state in S3, DynamoDB, etc. | A staff member who **forgets everything after each task**. Important notes must be written in a register (database) |
| **Cold start delays** | If a function **hasn't run in a while**, there's sometimes a slight delay (**cold start**) while AWS prepares a new environment. This adds a little latency, but AWS provides ways to mitigate it for critical functions | A **cold car engine in winter**: the first start takes longer, later starts are quick |

### Cold Start vs Warm Start

```text
 First call (COLD START)                                  Next calls (WARM START)
 ------------------------                                 ------------------------
 Download code -> Start runtime -> Init code -> RUN        RUN  (environment reused, fast)
 [        extra delay        ]                            
```

**Ways to reduce cold starts:**
- **Provisioned Concurrency:** keep a number of environments always warm (extra cost)
- Use lighter runtimes (Python/Node.js usually start faster than Java), keep the package small
- **SnapStart** (for Java) speeds up initialization
- Do heavy setup (e.g., creating SDK clients) **outside** the handler, so it's reused on warm starts

### Other Things to Remember

- Max **memory 10 GB**, limited **/tmp** storage
- Not for apps needing **specific OS access**, long-running processes, or **persistent connections** (e.g., a game server)
- Default **concurrency limit** (about 1,000 per Region) can cause **throttling** during extreme spikes unless increased

---

## ⚖️ 11. When to Use Lambda vs Alternatives

| **Use Lambda When...** | **Consider Alternatives (EC2, ECS/Fargate, Batch) When...** |
| :--- | :--- |
| Workloads are **event-driven** or have **sporadic traffic** | **Long-running tasks** are needed (more than 15 minutes) |
| **Automatic scaling** and **low maintenance** are priorities | **High-performance or consistent memory/CPU usage** is needed |
| Application requires **rapid development and iteration** | **Complex dependencies or specific OS requirements** are needed |
| **Low cost** is crucial, with **pay-per-use pricing** | Workloads need **continuous availability and control over resources** |

> **Rule of thumb:** *Short, event-based, spiky work → Lambda. Long, constant, heavy, or OS-specific work → EC2 / containers.*

### Lambda vs EC2

| Feature | **Lambda** | **EC2** |
| :--- | :--- | :--- |
| **Server management** | None (serverless) | You manage OS, patches, scaling |
| **Billing** | Per request + per ms of execution | Per second/hour the instance runs, even when idle |
| **Scaling** | Automatic, instant, per request | Needs Auto Scaling Group setup |
| **Max run time** | 15 minutes | Unlimited |
| **State** | Stateless | Can keep local state |
| **Best for** | Event-driven tasks, APIs, automation | Always-on apps, databases, custom software |
| **Analogy** | **Booking a cab** per ride | **Owning a car** |

---

## 💰 12. Pricing and Cost Tips (Simple View)

You pay for **(a) number of requests** and **(b) duration × memory**.

- **Cost example idea:** a function with 128 MB memory running for 200 ms uses a tiny fraction of a GB-second per call, so a million such calls cost very little (and the free tier may cover it).
- **Memory tuning:** more memory gives more CPU, so a function may finish faster. Sometimes a **higher memory setting is cheaper overall** because it runs for less time. Test different values.
- **Avoid infinite loops** (e.g., S3 function writing to its own trigger bucket).
- **Set a sensible timeout** so a stuck function doesn't run for 15 minutes.
- Use **budgets and alarms** in AWS Billing.

---

## ✅ 13. Quick Revision Summary

| # | Point |
| :---: | :--- |
| 1 | **Lambda** = serverless compute: upload code, AWS runs it **in response to events**, scales automatically and charges only for run time. |
| 2 | **Event-driven:** triggers from **S3, DynamoDB, API Gateway, CloudWatch/EventBridge** (also SNS, SQS, Kinesis). |
| 3 | **Automatic scaling:** 1,000 simultaneous requests are handled in parallel with no configuration. |
| 4 | **Pay-as-you-go:** billed per execution and per millisecond of duration. **No charge for idle time.** |
| 5 | **Use cases:** image processing, data transformation, real-time notifications, APIs, scheduled jobs. |
| 6 | **Languages:** Node.js, Python, Java, C# (.NET Core), Ruby, and **Custom Runtime API**. |
| 7 | **Limits:** **15-minute** max runtime, **stateless**, **cold start** delays. |
| 8 | **Use Lambda** for event-driven/sporadic, low-maintenance, fast-iteration, low-cost work. **Use alternatives** for long-running, consistent high-performance, complex OS/dependencies, or always-on workloads. |
| 9 | **S3 → Lambda → S3 pattern:** upload to the source bucket, function processes, and saves to the destination bucket, with an **IAM permissions policy**. |
| 10 | Use **two different buckets** to avoid infinite trigger loops. |
| 11 | Always **Deploy** after editing code, and check **CloudWatch Logs** for debugging. |
| 12 | Give functions **least-privilege IAM roles**. Keep secrets out of code. |

---

## 🎯 14. Common Interview Questions

1. **What is AWS Lambda?** A serverless compute service that runs your code in response to events, scales automatically, and charges only for the compute time used.
2. **What is meant by serverless?** You don't provision or manage servers. AWS handles infrastructure, scaling and availability.
3. **What triggers a Lambda function?** Events from S3, DynamoDB Streams, API Gateway, EventBridge/CloudWatch schedules, SNS, SQS, Kinesis, and more. It can also be invoked directly.
4. **What is the maximum execution time of a Lambda function?** 15 minutes.
5. **What is a cold start?** The extra delay when Lambda has to create a new execution environment for a function that has not been used recently. It can be reduced with Provisioned Concurrency, SnapStart (Java), smaller packages, and lighter runtimes.
6. **Is Lambda stateless? How do you store data?** Yes, it is stateless. Store data in S3, DynamoDB, RDS or other external services.
7. **How is Lambda billed?** By number of requests and by duration (in ms) multiplied by memory allocated. There's no charge when it is idle.
8. **How does Lambda scale?** Automatically, with one execution environment per concurrent request, up to the account/function concurrency limits.
9. **Which languages does Lambda support?** Node.js, Python, Java, C# (.NET), Ruby, and others through the Custom Runtime API or container images.
10. **How does a Lambda function get permission to access other AWS services?** Through its IAM **execution role**.
11. **When would you not use Lambda?** For long-running jobs (over 15 minutes), consistently heavy workloads, applications needing specific OS-level control, or when you need persistent connections.
12. **Lambda vs EC2?** Lambda is serverless, event-driven and pay-per-use. EC2 gives full control over a server you manage, billed for as long as it runs.
13. **How do you avoid an infinite loop with S3 triggers?** Write output to a different bucket (or a different prefix with filtered triggers), never to the same location that triggers the function.
14. **How do you run Lambda on a schedule?** With an Amazon EventBridge (CloudWatch Events) rule using `rate()` or `cron()` expressions.
