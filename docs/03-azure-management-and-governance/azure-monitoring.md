# 📊 Azure Monitoring

> **AZ-900 Domain:** Describe Azure Management and Governance (30–35%)
> **Objective:** Describe Azure Monitor, Log Analytics, Azure Monitor alerts, and Application Insights

---

## Azure Monitor

**Azure Monitor** is Azure's comprehensive monitoring platform. It collects, analyzes, and acts on telemetry data from your cloud and on-premises environments.

### What Azure Monitor Collects

| Data Type | What It Is | Examples |
|-----------|-----------|---------|
| **Metrics** | Numerical values describing a resource at a point in time | CPU usage, memory %, request count |
| **Logs** | Detailed records of events and activities | Error logs, audit trails, sign-in logs |
| **Traces** | Distributed tracing of requests through your application | Request path through microservices |

### What Azure Monitor Does

| Capability | How It Helps |
|-----------|-------------|
| **Visualize** | Dashboards, workbooks, Power BI integration |
| **Analyze** | Query logs with Log Analytics |
| **Alert** | Notify you when metrics cross thresholds |
| **Automate** | Trigger actions (e.g., auto-scale, run a function) based on conditions |

```mermaid
graph TB
    Sources["Data Sources<br/>VMs, Apps, Databases, Networks"]
    Sources --> AM["Azure Monitor"]
    AM --> Metrics["📈 Metrics"]
    AM --> Logs["📋 Logs"]
    Metrics --> Alerts["🔔 Alerts"]
    Logs --> LA["🔍 Log Analytics"]
    LA --> Alerts
    AM --> Insights["💡 Insights<br/>(Application Insights,<br/>VM Insights, etc.)"]
```

---

## Log Analytics

**Log Analytics** is the tool within Azure Monitor used to **query and analyze log data** using a powerful query language called **KQL (Kusto Query Language)**.

### Key Facts

| Feature | Detail |
|---------|--------|
| **Purpose** | Write queries to explore and analyze log data |
| **Query language** | Kusto Query Language (KQL) |
| **Data source** | Log Analytics workspace (a central repository for log data) |
| **Where to use** | Azure portal → Monitor → Logs |
| **Example query** | `Heartbeat | where TimeGenerated > ago(1h) | count` |

### Log Analytics Workspace

A **workspace** is the central repository where log data is stored. Multiple resources can send their logs to the same workspace for unified analysis.

> **Exam tip:** Log Analytics = where you query logs. Log Analytics workspace = where log data is stored.

---

## Azure Monitor Alerts

**Alerts** notify you when specific conditions are met in your monitoring data. They proactively catch issues before users notice them.

### How Alerts Work

| Component | What It Is |
|-----------|-----------|
| **Alert rule** | Defines the condition to monitor (e.g., CPU > 90% for 5 minutes) |
| **Action group** | Defines what happens when the alert fires (e.g., send email, SMS, call a webhook, trigger a Logic App) |
| **Severity** | 0 (Critical) to 4 (Verbose) |

### Alert Types

| Type | Based On | Example |
|------|---------|---------|
| **Metric alerts** | Metric thresholds | "Alert me when CPU exceeds 90%" |
| **Log alerts** | Log query results | "Alert me when error count > 100 in the last hour" |
| **Activity log alerts** | Azure activity events | "Alert me when a VM is deleted" |

### Alert Workflow

1. A **condition** is met (metric crosses threshold or log query returns results)
2. An **alert fires** (changes state to "Fired")
3. An **action group** executes (send notification, trigger automation)
4. Admin acknowledges and resolves the alert

---

## Application Insights

**Application Insights** is an Application Performance Management (APM) feature of Azure Monitor. It monitors live applications and detects performance anomalies.

### What It Monitors

| Feature | What It Does |
|---------|-------------|
| **Request rates and response times** | How fast your app responds |
| **Failure rates** | How often requests fail (exceptions, errors) |
| **Dependency tracking** | Performance of external calls (databases, APIs) |
| **Page views and load performance** | Client-side browser metrics |
| **User sessions and counts** | How many users, how they use the app |
| **Performance counters** | CPU, memory usage of the app server |
| **Smart detection** | Automatic alerts for anomalous patterns |
| **Availability tests** | Ping your app from multiple locations to check uptime |

### How to Enable

| Method | How |
|--------|-----|
| **SDK** | Add the Application Insights SDK to your application code |
| **Auto-instrumentation** | Enable without code changes (agent-based, for supported platforms) |

> **Exam tip:** Application Insights = monitors your APPLICATION's performance and usage. Azure Monitor = monitors your INFRASTRUCTURE (VMs, networks, etc.) and serves as the platform Application Insights runs on.

---

## How These Tools Relate

| Tool | What It Monitors | When to Use |
|------|-----------------|-------------|
| **Azure Monitor** | Everything — the platform | Central monitoring hub |
| **Log Analytics** | Logs (query and analyze) | Deep investigation with KQL |
| **Monitor Alerts** | Thresholds and conditions | Get notified of issues |
| **Application Insights** | Application performance | Monitor web apps and APIs |
| **Azure Advisor** | Best practices | Get optimization recommendations |
| **Azure Service Health** | Azure platform health | Track Azure outages |

---

## The Monitoring Tool Confusion Matrix

| "I want to..." | Use This |
|----------------|----------|
| Collect metrics and logs from VMs/resources | **Azure Monitor** |
| Write queries to investigate log data | **Log Analytics** (KQL) |
| Get notified when a metric threshold is crossed | **Azure Monitor Alerts** |
| Monitor my web app's response times and failures | **Application Insights** |
| Get recommendations to optimize cost/security/performance | **Azure Advisor** |
| Check if Azure itself is having problems | **Azure Service Health** |
| Check if my specific VM is healthy | **Resource Health** (part of Service Health) |
| Get a security score and threat alerts | **Microsoft Defender for Cloud** |

> **Analogy:** Think of Azure Monitor as the *dashboard* in your car (speed, fuel, engine temp). Log Analytics is the *diagnostic port* a mechanic plugs into. Alerts are the *warning lights*. Application Insights is the *dashcam* recording how you drive. Advisor is the *mechanic's advice* after an inspection. Service Health is the *road conditions report*.

---

## 🎯 Exam-Focused Notes

> **High-yield fact:** Azure Monitor is the umbrella platform. Log Analytics and Application Insights are features within it.

> **High-yield fact:** Log Analytics uses KQL (Kusto Query Language) to query data stored in a Log Analytics workspace.

> **High-yield fact:** Application Insights monitors live application performance and detects anomalies.

> **Common trap:** Azure Monitor ≠ Azure Advisor. Monitor = data collection, metrics, logs, alerts. Advisor = recommendations.

> **Don't confuse:** Log Analytics (query logs) vs. Azure Monitor alerts (notify on conditions). They work together — alerts can be based on log queries.

---

## 🧠 Exam Essentials

> **Memorize:** Azure Monitor collects metrics + logs · Log Analytics = KQL queries · Application Insights = app performance · Alert severity: 0 (Critical) to 4 (Verbose)

---

## Mini Recap

- **Azure Monitor:** Central monitoring platform — collects metrics, logs, and traces
- **Log Analytics:** Query log data using KQL in a workspace
- **Azure Monitor Alerts:** Proactive notifications when conditions are met (metric, log, activity log alerts)
- **Application Insights:** APM tool for monitoring live application performance
- Monitor is the umbrella; Log Analytics and Application Insights are features within it

---

## ✅ Practice Questions

1. **Which query language does Log Analytics use?**
   - A) SQL
   - B) KQL (Kusto Query Language)
   - C) Python
   - D) PowerShell

   <details><summary>Answer</summary>B — Log Analytics uses KQL to query log data.</details>

2. **A development team wants to monitor their web application for performance issues and user behavior. Which tool should they use?**
   - A) Azure Monitor metrics
   - B) Azure Advisor
   - C) Application Insights
   - D) Azure Service Health

   <details><summary>Answer</summary>C — Application Insights is designed for monitoring application performance, failures, and usage.</details>

3. **An admin wants to receive an email when CPU usage on a VM exceeds 95% for more than 5 minutes. What should they configure?**
   - A) Azure Policy
   - B) Azure Monitor alert with an action group
   - C) Azure Advisor
   - D) Resource lock

   <details><summary>Answer</summary>B — A metric alert rule monitors CPU %, and an action group sends the email notification.</details>

---

[← Previous: Azure Management Tools](azure-management-tools.md) | [Next: Foundational Extras →](../04-foundational-extras/how-cloud-works.md)
