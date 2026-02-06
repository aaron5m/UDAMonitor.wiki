# Cloud Logging with AWS CloudWatch

UDAMonitor can ship monitoring logs to AWS CloudWatch, providing a **cloud-based observability layer**.

## 0
1. Ensure your EC2 instance has git, cron, and IAM role for CloudWatch
2. clone the repo into your EC2 instance, modify config/urls.txt, and run start_monitor.sh
3. Start the Cloudwatch Agent
```
sudo amazon-cloudwatch-agent-ctl \
  -a fetch-config -m ec2 \
  -c file:/home/ec2-user/UDAMonitor/monitor/config/cloudwatch-agent.json \
  -s
```

## How it works
1. `run_monitor.sh` writes log entries locally to `logs/monitor.log`.
2. The **CloudWatch Agent** reads this file and ships new entries to CloudWatch Logs.
3. An **IAM role** attached to the EC2 instance grants secure, least-privilege permissions for logging.
4. Logs are grouped under the log group `UDAMonitor` in CloudWatch, with a log stream per EC2 instance.

<img style="width: 100%" alt="Screenshot 2026-02-06 at 10 07 18" src="https://github.com/user-attachments/assets/8bc5a27a-e694-4e19-9150-0accbc6eb260" />

