<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# VPC Monitoring with Flow Logs

**Project Link:** [View Project](https://nextwork.ai/projects/6954a600-a89e-56b0-886b-7054da118a3b)

**Author:** Jonathon Davila

---

## Introducing Today's Project!

### ✍️ What are we here to do today?

In this project, I will demonstrate VPC monitoring. I'm doing this project to learn how to monitor conenctions speed, what data is coming through, and show what is being blocked.

### What is Amazon VPC?

Amazon VPC is a virtual private cloud that lets you launch and isolate your AWS resources in a private network where you have full control over inbound and outbound traffic.

### How I used Amazon VPC in this project

In today's project, I used Amazon VPC to test setting up flow logs.

### One thing I didn't expect in this project was...

ne thing I didn't expect in this project was how thorough everything is in setting up a VPC—especially needing a custom trust policy for Flow Logs and having to update both VPCs' route tables after accepting the peering connection

### This project took me...

This project took me about 2 hours

## In the first part of my project...

### Step 1 - Set up VPCs

In this step, I will be creating two VPCs like in the last project to test my monitoring setup.

### Step 2 - Launch EC2 instances

In this step, I will be creating an EC2 instance for each subnet.

### Step 3 - Set up Logs

In this step, I will be setting up a VPC flow log doing this allows me to monitor all incoming traffic.

### Step 4 - Set IAM permissions for Logs

In this step, I will create an IAM policy which will allow my VPC flow log to create logs and send them to CloudWatch.

## Multi-VPC Architecture

I started my project by launching 2 VPcs. I created a single public subnet for each VPC.

The CIDR blocks for VPCs 1 and 2 are set up with unique IPV4 CDIR blocks. They have to be unique because I dont want there to be any overlapping with any traffic causing errors or conflicts.

### I also launched EC2 instances in each subnet

My EC2 instances' security groups let in the ICMP traffic from all IPV4 addresses. This is because this will allow the testing to allow a proper ping instead of blocking the incoming traffic.

![Multi-VPC Architecture](https://nextwork.ai/hopeful_purple_peaceful_turkey/uploads/6954a600-a89e-56b0-886b-7054da118a3b_e7fa8775)

## Logs

Logs are a feature that lets you see user logins, system issues, and keep an eye on whats going on in your system.

Log groups are essentially folders that group related log entries together by source or application, keeping them organized by region instead of mixing everything in one place.

![Logs](https://nextwork.ai/hopeful_purple_peaceful_turkey/uploads/6954a600-a89e-56b0-886b-7054da118a3b_e8398869)

### ✍️ What is a flow log?

Flow logs are a specific type of log that show all network traffic in and out of the VPC.

## IAM Policy and Roles

I created an IAM policy because it will allow the logs to be created and sent to the CloudWatch.

I also created an IAM role and attached the IAM policy to it, so I can assign those permissions specifically to VPC Flow Logs.

A custom trust policy is a way to restrict an IAM role so that only specific services can use it.

![IAM Policy and Roles](https://nextwork.ai/hopeful_purple_peaceful_turkey/uploads/6954a600-a89e-56b0-886b-7054da118a3b_4334d777)

## In the second part of my project...

### Step 5 - Ping testing and troubleshooting

In this step, I will test the conection between my two instances.

### Step 6 - Set up a peering connection

In this step, I will create a peering connection to allow the direct connect to VPC 2 privat IPV4 address.

### Step 7 - Analyze flow logs

In this step, I will check the flow logs to see what data has been noted.

## Connectivity troubleshooting

My first ping test between my EC2 instances had no replies, which means there is a connection issue

![Connectivity troubleshooting](https://nextwork.ai/hopeful_purple_peaceful_turkey/uploads/6954a600-a89e-56b0-886b-7054da118a3b_99d4ba42)

I could receive ping replies if I ran the ping test using the other instance's public IP address, which means they can connect and there is an issue with the private IP setup.

## Connectivity troubleshooting

Looking at VPC 1's route table, I identified that the ping test with Instance 2's private address failed because we need to set it up via the VPC peering connection. There is no direct connection to VPC 2 private IPV4 address.

### To solve this, I set up a peering connection between my VPCs

I also updated both VPCs' route tables so that there is a way for them to connect to one another.

![Connectivity troubleshooting](https://nextwork.ai/hopeful_purple_peaceful_turkey/uploads/6954a600-a89e-56b0-886b-7054da118a3b_7316a13d)

## Connectivity troubleshooting

I received ping replies from Instance 2's private IP address! This means that the two instances are now communicating privately.

![Connectivity troubleshooting](https://nextwork.ai/hopeful_purple_peaceful_turkey/uploads/6954a600-a89e-56b0-886b-7054da118a3b_4ec7821f)

## Analyzing flow logs

Flow logs tell us the source and destination IP addresses, the port used, the number of packets and bytes transferred and if it was accepted or rejected.

For example, the flow log I've captured tells us in this instance the connection was rejected.

![Analyzing flow logs](https://nextwork.ai/hopeful_purple_peaceful_turkey/uploads/6954a600-a89e-56b0-886b-7054da118a3b_d116818e)

## Logs Insights

Logs Insights is a CloudWatch feature that lets me run queries to filter, process, and analyze my log data, making it easier to troubleshoot issues and spot patterns like the busiest traffic routes between IP addresses.

I ran the Top 10 byte transfers by source and destination IP addresses query. This query analyzes the captured flow logs to find the ten pairs of source and destination IP addresses that transferred the most data between them, helping identify the busiest traffic routes and spot any heavy or unusual data transfers.

![Logs Insights](https://nextwork.ai/hopeful_purple_peaceful_turkey/uploads/6954a600-a89e-56b0-886b-7054da118a3b_3e1e79a1)
