# Log Operations

Room: [Log Operations](https://tryhackme.com/room/logoperations)

Room Prerequisite: [Intro to Logs](https://tryhackme.com/room/introtologs)

<img width="945" height="206" alt="image" src="https://github.com/user-attachments/assets/6b3db9d7-4037-41ed-8ac7-356e9ae73c69" />

## Log Configuration

﻿### Log Configuration Options

In log operations, there are multiple concerns about configuration approaches, and identifying the suitable configuration approach could be a pain point. 

Log configuration is a multifaceted operation that addresses security, operational stability, regulatory compliance, and debugging needs. Adequately configured logs are crucial in cyber security, operational efficiency, regulatory compliance, and software development, providing organisations with comprehensive system, asset, and resource management statistics. 

Let's look at and understand the scopes and differences of common purposes of log configuration.

**Security Purposes**

Logging and configuration for security purposes are typically planned to detect and respond to anomalies and security issues. For example, configuration to verify the authenticity of user activity to ensure authorisation control and timely detection of unauthorised access. The main focus areas of this approach are:
- Anomaly and threat detection
- Logging user authentication data
- Ensuring the system's integrity and data confidentiality

**Operational Purposes**

Logging and configuring for operational purposes is usually planned to detect and respond to system errors and identify action points to enhance the system's performance, continuity, and reliability. The main focus areas of this approach are:
- Proactively creating reports and notifications for on-system and component status
- Troubleshooting
- Capacity planning
- Service billing

**Legal Purposes**

Logging and configuring for legal purposes is similar to security purposes; it is usually planned to stay compliant and increase the alignment with regulations and obligations. Here, the laws, regulations, and compliance standards will vary depending on the work's scope, the data being processed, and the service area being provided. Therefore, each enrollment will come with a set of responsibilities and guidelines to follow. The main focus areas of this approach are:

Alignment with standards, compliance, regulations, and laws
- E.g. ISO 27001, COBIT, GDPR, PCI DSS, HIPAA, FISMA

**Debug Purposes**

Logging and configuring for debug purposes is usually planned to boost the system's reliability and enhance provided features by discovering the bugs and potential fault conditions. This configuration scope is not always implemented in the production environment and is mostly used for testing and developing purposes. The main focus areas of this approach are:
- Increasing visibility for the application debugging
- Enhancing efficiency
- Speeding up the development process

---

### Answer the questions below

1. Which of the given log purposes would be suitable to measure the cost of using a service?

```
Operational
```

2. Which of the given log purposes would be suitable for investigating application logs for enhancement and stability?

```
Debug
```

## Where To Start After Deciding the Logging Purpose

### Where To Start and What To Do After Deciding the Log Purpose?

If you already have an objective and scope plan but need help knowing how and where to start, you can use the meeting and brainstorming methods with your team.

Remember, each log configuration purpose is planned and implemented to fulfil a different goal. Questioning is one of the most common ways to identify needs and facilitate planning. Remember, each implementation is unique, but common base questions must be answered in almost any log configuration planning session. 

Remember, you will need additional steps like creating a detailed plan, choosing tools/technologies, establishing monitoring and review/analysis processes after answering the initial questions.

---

### Answer the questions below

You are a consultant working for a growing startup. As a consultant, you participated in a log configuration planning session. The company you work for is working to get compliant to process payment information. The given question set is being discussed.

Which question's answer can be "as much as mentioned in the PCI DSS requirements."?

```
How much do you need to log?
```

## Configuration Dilemma: Planning and Implementation

### Configuration Dilemma: Requirements, Aspirations, Resources, and Investment

Configuration dilemma reflects the challenges of implementation. As highlighted in the previous task, each log configuration scope comes with responsibilities, guidelines, and challenges. This means that the log configuration and logging are more than a simple practice of enabling logging from the assets and surviving among thousands of lines.

The main source of the dilemma is finding the balance between requirements, scope, details, and price (financial and labour costs, risks, and investment).

A comprehensive risk assessment, prioritising security, compliance, and legal needs will be helpful to navigate this dilemma. Finding the balance in "operational and management" level decisions and achieve secure, efficient, proactive, resilient, and sustainable outcomes in the ever-evolving threat/IT landscape and technical operations.

---

### Translating "Requirements" and "Aspirations" To Operational Level

Let's take a closer look at exactly how the dilemma arose.

| **Base Requirements** | **Aspirations for Better Insights** |
| :--- | :--- |
| - What happened?<br><br>- When did it happen?<br>  - With time data (if possible).<br><br>- Where did it happen?<br>  - Network, system, folder, path, interface.<br><br>- Who/What caused it to occur?<br><br>- From which log source? | - Is it possible to have more data?<br>  - More details.<br><br>- How sure can I be that this is true?<br><br>- What is affected?<br><br>- What will happen next?<br><br>- Is there anything else that requires attention?<br><br>- What should I do about the incident? |

While the main focus is the same, two question sets represent two distinct dimensions of logging and analysis:
- The base part heavily relies on an incident detection mindset. Still, it provides a solid framework for logging and analysis but is reactive. The requirements are a good place to start, but it is primarily helpful against known threats.
- The aspirations part is more focused on a threat-hunting mindset. Therefore, it is proactive and requires more resources due to the need to go above and beyond. Therefore, this part is more helpful against advanced and sophisticated threats.

---

### Answer the questions below

The session continues, and your teammates need your help; they will negotiate for logging budget and operation details. As a consultant, you must remind them of a vital point:

Which requirements are non-negotiable?

```
Operational and Security Requirements
```

## Principles and Difficulties

### Logging Principles

Logging is a critical aspect of the cyber-security and IT operations. It is a process that is as burdensome as functional and requires active resource utilisation. Therefore, it is crucial to implement a proper logging operation and ensure its effectiveness and efficiency. 

There are multiple principles which help achieve the mentioned goal. The table below highlights some of the essentials.

| **Category** | **Requirements** |
| :--- | :--- |
| **Collection** | - Define the logging purpose.<br><br>- Collect what you will need and use.<br><br>- Do not collect irrelevant data.<br><br>- Avoid log noise. |
| **Format** | - Log at the correct level and detail.<br><br>- Implement a consistent log format.<br><br>- Ensure that timestamps in logs are accurate and synchronised. |
| **Archiving and Accessibility** | - Define log retention policies and implement them.<br><br>- Store log data and make sure the important part is available for analysis.<br><br>- Create backups of stored log data and used systems. |
| **Monitoring and Alerting** | - Create alerts and notifications for important and noteworthy cases.<br><br>- Focus on actionable alerts and avoid noise. |
| **Security** | - Protect logs by implementing access controls.<br><br>- Implement encryption if required.<br><br>- Use a dedicated log management solution. |
| **Continuous Change** | - Logging sources, types, and messages are constantly changing and being updated.<br>  - Be open to continuous change.<br><br>- Train your personnel. |

---

### Challenges

Challenges are as much a part of log management as principles. However, most of them can be addressed in the planning section. The table below highlights the main challenges of logging.

| **Category** | **Challenges** |
| :--- | :--- |
| **Data Volume and Noise** | - Having multiple data sources to deal with.<br><br>- Differences in the log volumes created by applications.<br>  - Some applications generate an insufficient amount of logs.<br>  - Large-scale applications could generate massive log volumes.<br><br>- Some logs can provide non-essential data and make the identifying process difficult. |
| **System Performance and Collection** | - Log collection can slow down the system's performance.<br><br>- Systems are not always "state of the art".<br>  - Some "sensitive" or "ancient" systems are impossible to touch.<br><br>- Deployment and optimisation challenges.<br>  - Managing system and agent version updates and synchronisation in large-scale networks is overwhelming. |
| **Process and Archive** | - Having multiple data formats to deal with.<br>  - Parsing different data sources and formats is time-consuming and error-prone.<br><br>- Balancing the log retention can be challenging.<br>  - Especially when dealing with many compliance regulations and standards. |
| **Security** | - Ensuring data security is a task/challenge in itself. |
| **Analysis** | - Combining, correlating, and analysing data from multiple sources to understand the context of an incident is a time-consuming process that requires significant computing resources and expertise.<br>  - Achieving this in real-time is also another challenge in the same scope.<br>  - Avoiding false positives/negatives is overwhelming. |
| **Misc** | - Lack of planning and roadmap.<br><br>- Lack of financial resources/budget.<br><br>- Lack of implementation scenarios, playbooks, and exercises.<br><br>- Lack of technical skills to implement, maintain, and analyse.<br><br>- Focusing on log collection instead of the analysis phase.<br><br>- Ignoring human factors and potential system errors. |

---

### Answer the questions below

1. Your team is working on policies to decide which logs will be stored and which portion will be available for analysis. Which of the given logging principles would be implemented and improved?

```
Archiving and Accessibility
```

2. Your team implemented a brand new API logging product. One of the team members has been tasked with collecting the logs generated by that new product. The team member reported continuous errors when transferring the logs to the review platform. In this case, which of the given difficulties occurs?

```
Process and Archive
```

## Common Mistakes and Best Practices

Logging is a continuous and live operation which needs continuous maintenance and improvement. Therefore, the infamous "if it works, don't touch it!" approach is unacceptable. The threats and computing technologies evolve and change; therefore, you must update your configurations and adapt the changes accordingly.

| **Mistakes ("Don'ts")** | **Best Practices ("Dos")** |
| :--- | :--- |
| - Logging sensitive information!<br><br>- Creating logs by yourself.<br><br>- Having uncollected logs.<br><br>- Collecting everything but not analysing.<br><br>- Collecting logs without proper planning and configuration.<br><br>- Having systems that lack the planned/required log configuration.<br><br>- Skipping the scale, testing, and functionality analysis.<br><br>- Focusing on edges and skipping the internal systems in analysis.<br><br>- "Searching for what you want to find" and "Not investigating what you see".<br><br>- Forgetting that the process takes the form of proper planning, management, and analysis. | - Create a suitable log configuration and plan according to your systems.<br><br>- Implement testing on scale, functionality, and operational stability.<br><br>- Exclude logging sensitive information!<br><br>- Secure your logs.<br><br>- Create meaningful alerts/notifications.<br><br>- Focus on having insights on actionable and impactful results.<br><br>- Train your analysts and enhance their skills.<br><br>- Update/maintain your operation plans and components/assets as needed. |

---

### Answer the questions below

As a consultant, you are doing a comprehensive risk assessment and noticed that one of the development teams implemented a custom script to generate logs for an old system, which omits loggings at some phases.

What you would call this? (Mistake or Practice?)

```
Mistake
```







