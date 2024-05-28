# 1. [How Slack Built a Distributed Cron Execution System for Scale](https://blog.bytebytego.com/p/how-slack-built-a-distributed-cron)

Slack, a $28 billion company with 35+ million users, did a scale-up solution for its cron execution workflow that handles critical functionalities. Instead of moving to some other new-age solutions, they rebuilt their cron execution system from the ground up to run jobs reliably at their scale. lack faced challenges in maintaining the reliability of its notification system, which largely depended on cron jobs. Cron jobs are used to automate repetitive tasks. You can configure a cron job to ensure that specific scripts or commands run at predefined intervals without manual intervention.

### The Issues with Cron Jobs
* Maintainability Issues: Managing many cron scripts on a single node became cumbersome and error-prone as Slack’s functionalities expanded. Tasks like updating, troubleshooting, and monitoring the scripts required a lot of effort from the engineering team.

* Cost-ineffective Vertical Scaling: As the number of cron scripts increased, Slack tried to vertically scale the node by adding more CPU and RAM. However, this approach quickly became cost-ineffective, as the hardware requirements grew disproportionately to the number of scripts.

* Single Point of Failure: Relying on a single node to execute all cron jobs introduced a significant risk to Slack’s critical functionality. Any misconfigurations, hardware failures, or software issues on the node could bring down the entire notification system.

### The High-Level Cron Execution Architecture

![image](https://github.com/sidharth-sid/CheatCode/assets/43243364/57a59f72-8d54-439e-bf35-be4f5038bd14)

## Scheduled Job Conductor
It was written in Go and deployed on Bedrock (Slack’s in-house platform that wraps around Kubernetes).
The new service mimics the behavior of cron by utilizing a Go-based cron library while benefiting from the scalability and reliability provided by Kubernetes. 
* Simplified deployment
* Custom resource definitions specific to Slack’s infrastructure
* Enhanced monitoring and logging
* Integration with Slack’s infrastructure

A couple of advantages of the leader-follower architecture are as follows:

Rapid Failover: If the leader pod goes down, Kubernetes can quickly promote one of the standby pods to take over the work. This minimizes downtime and makes the cron execution service highly available.

Simplified Synchronization: Slacks avoids the complexity of dealing with conflicts by having a single leader.

![image](https://github.com/sidharth-sid/CheatCode/assets/43243364/816edb18-141b-448e-85e6-7838776d6835)

## The Job Queue
![image](https://github.com/sidharth-sid/CheatCode/assets/43243364/cabf8790-511c-44cf-822e-92a9351a904a)

The key components of the job queue architecture are as follows:

Kafka: Jobs are initially stored in Kafka since it provides durable storage. Kafka ensures that jobs are persisted and can be recovered in case of system failures or backups.

Redis: From Kafka, jobs are moved into Redis (an in-memory data store) for short-term storage. Redis allows additional metadata, such as the identity of the worker executing the job, to be stored alongside the job itself. This metadata is important for tracking and managing job execution.

Job Workers: Jobs are dispatched from Redis to job workers, which are nodes that execute the script. Each job worker is capable of running the scripts associated with the jobs it receives.

## Vitess Database Table for Job Tracking
To boost the reliability of their cron execution service, Slack also employed a Vitess table for deduplication and job tracking.
Vitess is a database clustering system for horizontal scaling of MySQL. It provides a scalable and highly available solution for managing large-scale data. This helps in the deduplication of scripts and Job Tracking and Monitoring

# 2. [How Facebook served billions of requests per second Using Memcached](https://blog.bytebytego.com/p/how-facebook-served-billions-of-requests)