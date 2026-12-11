# Enabling High Availability and Fault Tolerance with ELB and Auto Scaling


## The Problem
Applications that rely on a single instance can create a bottleneck and a single point of failure. If that instance crashes or stops responding, the entire system may experience downtime. Application owners need to ensure their applications remain available. Using an Elastic Load Balancer (ELB) with Auto Scaling can improve availability and fault tolerance.

An **Application Load Balancer (ALB)** is a type of **Elastic load balancer (ELB)** that automatically distributes traffic to multiple targets to better handle workloads. The targets can be multiple EC2 instances located in multiple Availability Zones (AZs). Application Load Balancers are best used for HTTP/HTTPS traffic and they provide advanced request routing capabilities.

#### To configure an ALB for your system, you must define:
- A **target group** which will specify the instances that the load balancer will direct traffic to.
- It will also need to use a **listener** for receiving HTTP request traffic being sent to the application.

**Auto Scaling** is a service used to automatically increase/decrease the number of running EC2 instances based on a metrics that track real-time data such as CPU Utilization. It is designed to scale your application based on demand to ensure that it has enough resources to handle the workloads and you only pay for resources that you need.

#### There are several components of Auto Scaling:
- **Auto scaling groups** are a collection of the EC2 instances that are treated as a logical grouping for scaling and management. 
- **Launch templates** include the configurations that the ASGs use to launch new EC2 instances, specifying the resources for instance deployment. 
- **Scaling policies** define the specific actions that an auto scaling group to take in response to conditions or alarms, this will determine whether it will need to scale instances up or down.

By integrating the ALB with Auto Scaling, we can ensure that traffic is evenly distributed across all instances deployed with the auto scaling group. This helps in keeping the application available and operational even if several instances fail, enhancing reliability without the need of manual deployment.


## What I Built
A self-healing web server application that uses an **Application Load Balancer (ALB)** to distribute traffic across an **Auto Scaling Group (ASG)** of EC2 instances. The ALB accepts HTTP traffic with a listener and forwards it to a target group. An ASG launches EC2 instances from a launch template and registers or de-registers them with the target group automatically. The system automatically replaces unhealthy instances, using scaling policies to scale capacity based on CPU demand, ensuring high availability across multiple Availability Zones.

![diagram](images/00_diagram.png)

### CloudFormation deployment breakdown

- **Network inputs:**
    * For production environments, use private subnets for instances and provide internet access through a NAT gateway. This project uses public subnets for simplicity.
    * Place the Application Load Balancer (ALB) and instance subnets in at least two Availability Zones (AZs).
    * Include subnets in the intended AZs in the Auto Scaling group (ASG)'s `VPCZoneIdentifier` property.
    * Ensure that the target group, ALB, instances, and subnets are in the same VPC.

- **Security groups:**
    * Create a load-balancer security group that allows `HTTP` traffic on port `80` from the internet.
    * Create a separate instance security group that allows `HTTP` traffic only from the load-balancer security group.
    * Attach the instance security group to the launch template. This prevents clients from bypassing the load balancer and accessing the instances directly.

 - **Traffic path:**
    * Create the ALB, target group, and listener.
    * Configure the listener to forward traffic to the target group.
    * Configure the target group’s health check to use the path `/` and accept the success code `200`.
    * Expose the ALB DNS name through a CloudFormation output, for example, `!GetAtt MyLoadBalancer.DNSName`.

- **Instance and scaling resources:**
    * Create a launch template that specifies the AMI, instance type, instance security group, and startup script.
    * Create the ASG and set its `TargetGroupARNs` property to reference the target group. The key connection is `TargetGroupARNs` under `AutoScalingGroup`.
    * The ASG automatically registers and de-registers its instances with the target group.
    * Do not add fixed instance IDs to the target group’s `Targets` property.

- **Health and scale-out:**
    * Set `HealthCheckGracePeriod` to allow for application startup before the ASG acts on load-balancer health failures. Adjust this period to match the application’s actual boot time.
    * With `HealthCheckType`: ELB, the ASG can replace instances that the target group reports as unhealthy.
    * Ensure that the target group’s health-check path returns the configured success code once the web server is ready.
    * Configure the target tracking policy, swapping out simple scaling to target tracking scaling, this will adjust capacity to keep average CPU usage near the target value. Target tracking creates and manages its own CloudWatch alarms.

- **Deploy and verify:**
    * Deploy the CloudFormation stack and verify that the listener, target group, and ASG are created successfully.
    * Confirm that the targets become healthy, then test the ALB DNS name.
    * A CloudFormation output can expose the DNS name using `!GetAtt LoadBalancer.DNSName`.
    * Verify that new instances are created successfully. You may need to include the `LatestVersionNumber` configuration to use the latest launch template version.

![image](images/01_image.png)
![image](images/02_image.png)


## The Decisions
- **ALB in front of EC2 instances:** The ALB provides a single entry point, distributes requests, and performs health checks. The target group is used to identify targets to which traffic is distributed and gives the ASG a place to register its changing set of instances.

- **Separate security groups:** The ALB and EC2 instances use separate security groups rather than a single shared group. This ensures that EC2 instances accept traffic only from the load balancer. Clients can reach the ALB, while the instances accept HTTP traffic only from the ALB’s security group.

- **ELB health checks:** The ASG’s `HealthCheckType` is set to `ELB` rather than the default, `EC2`. This allows the system to terminate instances that are shown as “running” from a hardware perspective but are failing to respond to HTTP requests at the application level.

![image](images/03_image.png)
![image](images/04_image.png)
![image](images/05_image.png)

## What Broke
- A common issue when integrating an ELB target group with an ASG is defining static targets. The target group needs to include new instances created by the ASG, which automatically registers them. To enable this, remove the target group’s `Targets` property and set `TargetGroupARNs` on the ASG.


## The Result
- The CloudFormation stack deploys an Application Load Balancer (ALB) and an Auto Scaling group (ASG). The ASG maintains a desired capacity of two EC2 instances, with a minimum of one and a maximum of three. It can adjust capacity according to its scaling policies and deploy EC2 instances across multiple Availability Zones (AZs).
- Instances launched by the ASG are automatically registered with the ALB’s target group. The ALB listener receives traffic and forwards requests only to healthy EC2 instances in that target group. The ASG replaces failed instances and maintains the desired capacity. Together, the ALB and ASG improve fault tolerance and availability for the application.
