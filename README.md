# Application Load Balancer with three EC2 web servers

Build an internet-facing Application Load Balancer (ALB) in the AWS console. Each Apache server returns its hostname so you can see which instance handled a request to the same DNS name.

```mermaid
flowchart TD
    Client[Browser or curl] -->|HTTP 80| ALB[Public ALB in zones A and B]
    ALB -->|Default listener rule| TG[Target group web-tg]
    TG --> A1[web-1 in zone A]
    TG --> B[web-2 in zone B]
    TG --> A2[web-3 in zone A]
```

The **listener** accepts HTTP requests. Its default rule forwards them to a **target group**, the set of registered instances. The ALB checks each server by requesting `/index.html`.

> **Lab scope** — HTTP is unencrypted. Use sample data only. EC2, EBS, public IPv4 addresses and the ALB can incur charges. Follow the cleanup steps when finished.

## 1. Prepare the network

Use one AWS Region and an account with permission to manage EC2, security groups and Elastic Load Balancing.

- Choose one VPC with two public subnets in different Availability Zones. Call them A and B for this lab. Each subnet should be /27 or larger with at least eight free IPv4 addresses for ALB scaling.
- Verify both subnet route tables have a route from `0.0.0.0/0` to an internet gateway. An unmodified default VPC is a convenient starting point.
- This lab gives each instance a public IPv4 address for outbound package downloads. The ALB reaches instances through their private addresses.

## 2. Create two security groups

In **EC2 → Security Groups**, create both groups in the chosen VPC, then edit their rules. Select the other group's ID wherever a group name appears below.

| Group | Direction | Traffic | Source or destination |
| --- | --- | --- | --- |
| `alb-sg` | Inbound | TCP 80 | My IP (your public IPv4 address with /32) |
| `alb-sg` | Outbound | TCP 80 | `web-sg` |
| `web-sg` | Inbound | TCP 80 | `alb-sg` only |
| `web-sg` | Outbound | All traffic | Default outbound rule for package downloads |

Replace the default outbound rule on `alb-sg` with the rule above. No inbound SSH or HTTPS rule is needed. Run the tests from the network allowed by **My IP**.

## 3. Launch the Apache servers

Open **EC2 → Instances → Launch instances**. Launch each server separately using the same settings and startup script.

| Name | Subnet | AMI | Instance type |
| --- | --- | --- | --- |
| `web-1` | A | Amazon Linux 2023 (x86_64) | `t3.micro` |
| `web-2` | B | Amazon Linux 2023 (x86_64) | `t3.micro` |
| `web-3` | A | Amazon Linux 2023 (x86_64) | `t3.micro` |

Enable **Auto-assign public IP**, select only `web-sg` and proceed without a key pair if you don't need shell access. Before each launch, paste this into **Advanced details → User data**.

```bash
#!/bin/bash
set -euo pipefail
dnf install -y httpd
printf '<h1>Web Server Running</h1><h2>Hostname: %s</h2>\n' "$(hostname)" > /var/www/html/index.html
systemctl enable --now httpd
```

User data runs as root on first boot. Allow a few minutes for installation even after EC2 reports **Running**.

## 4. Register the targets

1. Open **EC2 → Target Groups → Create target group**.
2. Choose **Instances**, name it `web-tg`, select **HTTP**, port **80**, **IPv4** and the same VPC.
3. Set the health check to **HTTP**, traffic port, path `/index.html` and success code `200`.
4. Choose **Next**, select all three instances on port 80, then choose **Include as pending below → Create target group**.

## 5. Create the load balancer

1. Open **EC2 → Load Balancers → Create load balancer → Application Load Balancer**.
2. Enter `my-load-balancer`, choose **Internet-facing** and **IPv4**.
3. Select the same VPC and map both zones to public subnets A and B.
4. Select only `alb-sg`. Set the **HTTP:80** listener's default action to **Forward to** → `web-tg`.
5. Create the ALB. Wait for **Active**, then open **Target Groups → web-tg → Targets** and confirm all three targets are **Healthy**.

## 6. Verify traffic distribution

Copy the **DNS name** from the ALB details. Open `http://<ALB-DNS-name>/` in a browser. To count replies by server, replace the placeholder below with the DNS name alone and run in Bash.

```bash
ALB_DNS='replace-with-your-alb-dns-name'
for i in {1..12}; do
  curl -fsS --max-time 10 "http://${ALB_DNS}/index.html"
done | sort | uniq -c
```

Example output with the HTML tags preserved:

```text
4 <h1>Web Server Running</h1><h2>Hostname: ip-172-31-10-21.ec2.internal</h2>
4 <h1>Web Server Running</h1><h2>Hostname: ip-172-31-12-32.ec2.internal</h2>
4 <h1>Web Server Running</h1><h2>Hostname: ip-172-31-25-43.ec2.internal</h2>
```

Different hostnames confirm that multiple servers handled requests. Counts can vary.

**Optional exercise** — Deregister `web-3` from `web-tg`. Wait for draining to finish and repeat the test. Only two hostnames should appear. Register `web-3` again on port 80 and wait for **Healthy**.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Browser times out | Use HTTP, verify your current IP in `alb-sg` and check the internet gateway routes. |
| Target shows Unused | Confirm its zone is mapped and the listener forwards to `web-tg`. |
| Health check times out | Check both security groups for TCP 80 and confirm Apache started. |
| Health check returns 404 | Match the path to `/var/www/html/index.html` using URL path `/index.html`. |
| Apache installation fails | Verify public IPv4 and outbound access. If you have shell access, inspect `/var/log/cloud-init-output.log`. |

## 7. Clean up

Remove only the resources created for this lab.

1. Delete `my-load-balancer` and wait for deletion to finish. This removes the listener that references the target group.
2. Delete `web-tg`. Deleting the group leaves the instances running.
3. Terminate all three lab instances and check for retained EBS volumes.
4. Remove the rules referencing the other security group from both groups. Once the network interfaces are released, delete `alb-sg` and `web-sg`.

## AWS references

- [ALB subnets and network requirements](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html)
- [Security groups for an ALB](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-update-security-groups.html)
- [Target group health checks](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html)

## 👨‍💻 Author

**Atul Kamble**

- 💼 [LinkedIn](https://www.linkedin.com/in/atuljkamble)
- 🐙 [GitHub](https://github.com/atulkamble)
- 🐦 [X](https://x.com/Atul_Kamble)
- 📷 [Instagram](https://www.instagram.com/atuljkamble)
- 🌐 [Website](https://www.atulkamble.in)

