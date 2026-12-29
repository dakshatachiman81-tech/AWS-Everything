# Amazon CloudWatch

<p align="center">
  <img src="https://img.shields.io/badge/AWS-CloudWatch-orange?style=for-the-badge&logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/Category-Monitoring-blue?style=for-the-badge" />
</p>

> Amazon CloudWatch is an AWS monitoring and observability service used to collect metrics, logs, events, and alarms from AWS resources and applications.

## 1. What is Amazon CloudWatch?

**Amazon CloudWatch** helps monitor AWS infrastructure, applications, and services in real time. It provides visibility into resource utilization, application performance, operational health, and system behavior.

It helps DevOps engineers detect issues, troubleshoot failures, create alarms, and automate responses.

## 2. CloudWatch Architecture

```mermaid
flowchart TD
    A[AWS Resources] --> B[Amazon CloudWatch]
    A1[EC2] --> B
    A2[RDS] --> B
    A3[ELB] --> B
    A4[Lambda] --> B

    B --> C[Metrics]
    B --> D[Logs]
    B --> E[Events]

    C --> F[Dashboards]
    C --> G[CloudWatch Alarms]
    D --> H[Logs Insights]
    E --> I[EventBridge / Actions]

    G --> J[SNS Notifications]
    G --> K[Auto Scaling Actions]
```

## 3. Key Components and Features

| Component           | Description                                                                |
| ------------------- | -------------------------------------------------------------------------- |
| Metrics             | Measures resource performance and utilization.                             |
| Logs                | Collects and stores application and system logs.                           |
| Alarms              | Monitors metrics and triggers actions when thresholds are breached.        |
| Dashboards          | Displays monitoring information in a visual format.                        |
| Log Groups          | Organizes log streams.                                                     |
| Log Streams         | Stores log events from a particular source.                                |
| CloudWatch Agent    | Collects system-level metrics and logs from EC2 and on-premises servers.   |
| Logs Insights       | Queries and analyzes log data.                                             |
| Metric Filters      | Extracts metrics from log data.                                            |
| Anomaly Detection   | Identifies unusual metric behavior using machine learning.                 |
| Container Insights  | Monitors containerized applications running on ECS and EKS.                |
| Application Signals | Provides application performance monitoring and service health visibility. |

## 4. CloudWatch Monitoring Types

| Monitoring Type           | Description                                                       |
| ------------------------- | ----------------------------------------------------------------- |
| Basic Monitoring          | Standard AWS service metrics at the default collection frequency. |
| Detailed Monitoring       | Provides more frequent metric collection for supported services.  |
| Custom Metrics            | Allows applications to publish their own metrics.                 |
| Infrastructure Monitoring | Tracks CPU, memory, disk, and network utilization.                |
| Application Monitoring    | Tracks application performance, errors, and latency.              |

## 5. CloudWatch Alarm Workflow

```mermaid
flowchart TD
    A[Monitor EC2 CPU Utilization] --> B[CloudWatch Metric]
    B --> C{CPU > 80%?}
    C -->|Yes| D[Alarm State]
    C -->|No| E[OK State]
    D --> F[SNS Notification]
    F --> G[Email Alert]
    D --> H[Auto Scaling Action]
```

## 6. Important Metrics

| AWS Service | Metrics                                                     |
| ----------- | ----------------------------------------------------------- |
| EC2         | CPUUtilization, NetworkIn, NetworkOut, StatusCheckFailed    |
| RDS         | CPUUtilization, FreeStorageSpace, DatabaseConnections       |
| ALB         | RequestCount, TargetResponseTime, HTTPCode_Target_5XX_Count |
| EBS         | VolumeReadBytes, VolumeWriteBytes, VolumeQueueLength        |
| Lambda      | Invocations, Errors, Duration, Throttles                    |
| ECS         | CPUUtilization, MemoryUtilization                           |

**Note:** Memory and disk utilization are not automatically available as standard EC2 metrics. The CloudWatch Agent is generally required to collect them.

## 7. Hands-on: Configure CloudWatch Alarm

1. Open AWS Management Console.
2. Search for **CloudWatch**.
3. Navigate to Metrics.
4. Select EC2 Metrics.
5. Choose the EC2 instance.
6. Select CPUUtilization.
7. Click Create Alarm.
8. Configure the threshold, for example CPU utilization greater than 80%.
9. Configure an SNS notification.
10. Create the alarm.

## 8. CloudWatch Logs

CloudWatch Logs collects and stores log data from applications and AWS resources.

**Log Structure:**

```text
CloudWatch Logs
    |
    |-- Log Group
          |
          |-- Log Stream 1
          |-- Log Stream 2
          |-- Log Stream 3
```

Common log sources:

- EC2 application logs
- Linux system logs
- Lambda execution logs
- ECS container logs
- EKS application logs

## 9. Security and Best Practices

- Follow IAM least-privilege permissions.
- Configure appropriate log retention periods.
- Encrypt sensitive log data.
- Create alarms for critical infrastructure metrics.
- Use dashboards for centralized monitoring.
- Enable CloudWatch Agent for system-level metrics.
- Avoid logging passwords, credentials, and sensitive information.
- Use SNS for operational notifications.

## 10. Common Troubleshooting

| Issue                     | Possible Solution                                      |
| ------------------------- | ------------------------------------------------------ |
| Metrics not visible       | Verify monitoring configuration and IAM permissions.   |
| Memory metrics missing    | Install and configure CloudWatch Agent.                |
| Logs not appearing        | Check agent configuration and log permissions.         |
| Alarm not triggering      | Verify threshold, evaluation periods, and metric data. |
| High CPU utilization      | Investigate processes and application workload.        |
| Logs Insights query fails | Check query syntax and selected time range.            |

## 11. CloudWatch Use Cases

- Monitor EC2 CPU, memory, and disk utilization.
- Monitor application performance.
- Detect infrastructure failures.
- Configure automated alerts.
- Monitor Docker, ECS, and EKS workloads.
- Troubleshoot production incidents.
- Track AWS resource utilization.

## 12. Official Documentation

- [Amazon CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
- [CloudWatch Metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/working_with_metrics.html)
- [CloudWatch Logs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html)
- [CloudWatch Alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)
- [CloudWatch Agent](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Install-CloudWatch-Agent.html)

---

<p align="center">
  <b>☁️ Monitor • Analyze • Optimize • Automate</b>
</p>
