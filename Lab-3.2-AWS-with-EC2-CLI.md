## Lab 3.2 AWS with EC2 CLI

## LAB STEPS & DELIVERABLES:

1.

#### *Launch Instances from CLI*

Re copy this info to the `~/.aws/credentials` file.

<img width="502" height="443" alt="Screenshot 2026-03-11 at 4 32 53 PM" src="https://github.com/user-attachments/assets/df95b56d-3686-4088-8eba-6793a6eedfe3" />

Then I used this command to start a `Linux` instance:

```
aws ec2 run-instances --image-id ami-02dfbd4ff395f2a1b --count 1 --instance-type t3.micro --key-name newKey --security-groups scott_SG_us-east-1 --region us-east-1
```

Change the AMI ID for windows. This is the command that I used to start a `Windows` instance:

```
aws ec2 run-instances --image-id ami-031283482dcfced88 --count 1 --instance-type t3.micro --key-name newKey --security-groups scott_SG_us-east-1 --region us-east-1
```

Then after starting the new instances I ran this command:

```
aws ec2 describe-instances
```

2.

#### *Query specific information on Instances from CLI*

### Deliverable 1:

This command displays only the instance ids for both of the running instances.

```
aws ec2 describe-instances --filters "Name=instance-state-name,Values=running" --query 'Reservations[].Instances[].InstanceId' --output text
```

<img width="629" height="176" alt="Screenshot 2026-03-11 at 4 51 29 PM" src="https://github.com/user-attachments/assets/e2afa1b2-0c4d-499c-83ac-a3f7705c7f71" />


### Deliverable 2:

This command displays a table with the instance ID's and the public IP's for the running instances:

```
aws ec2 describe-instances --filters "Name=instance-state-name,Values=running" --query 'Reservations[].Instances[].{InstanceId:InstanceId,PublicIp:PublicIpAddress}' --output table
```

<img width="625" height="281" alt="Screenshot 2026-03-11 at 4 56 37 PM" src="https://github.com/user-attachments/assets/a1fb37e9-6bf9-4e84-8441-8ef37aecd27a" />

### Deliverable 3:


This command displays a table with the instance ID's and the public IP's for only the running Windows instances:

```
aws ec2 describe-instances --filters "Name=instance-state-name,Values=running" "Name=platform,Values=windows" --query 'Reservations[].Instances[].{InstanceId:InstanceId,PublicIp:PublicIpAddress}' --output table

```

<img width="632" height="257" alt="Screenshot 2026-03-11 at 4 58 56 PM" src="https://github.com/user-attachments/assets/2bfad582-b31f-4d6e-828d-2e81dfb48eda" />

3.

#### *Use RDP to Connect to your Windows Instance*

On the EC2 Console click on the windows instance and click connect.

<img width="491" height="157" alt="Screenshot 2026-03-11 at 5 00 45 PM" src="https://github.com/user-attachments/assets/1f2b2a75-2d41-4fec-9bec-adac0a00e5d6" />

Then change to the *RDP Client* tab.

<img width="153" height="67" alt="Screenshot 2026-03-11 at 5 01 17 PM" src="https://github.com/user-attachments/assets/3d4f053a-c43d-426b-bd14-1141e76a645a" />

Click download for the `.rdp` file

<img width="306" height="84" alt="Screenshot 2026-03-11 at 5 03 24 PM" src="https://github.com/user-attachments/assets/34a030af-cff9-4cc4-ba95-a6c94bfe27da" />

Next decrypt the password for rdp with your private key.

If you are on MAC make sure to download the *Windows App*.

Then add a new PC on the Windows App and input the credentials for rdp.

<img width="496" height="558" alt="Screenshot 2026-03-11 at 5 10 01 PM" src="https://github.com/user-attachments/assets/d8d249a2-6a03-4a32-8634-9126f26ed423" />

Add the Public IP of Public DNS.

<img width="401" height="64" alt="Screenshot 2026-03-11 at 5 11 53 PM" src="https://github.com/user-attachments/assets/418c9f38-e70c-47a9-b431-9b6858b2d358" />

Next if you can connect this could because we need to allow the connection.

<img width="1177" height="92" alt="Screenshot 2026-03-11 at 5 13 15 PM" src="https://github.com/user-attachments/assets/7778883e-d28c-49e8-81bf-663abd754c8d" />

Go to Security groups and add this rule to the security group the windows instance is on.

<img width="869" height="118" alt="Screenshot 2026-03-11 at 5 14 53 PM" src="https://github.com/user-attachments/assets/86ae7dcb-26b3-4cf4-8e81-d8572df33c31" />

### Deliverable 4:

<img width="1023" height="660" alt="Screenshot 2026-03-11 at 5 18 16 PM" src="https://github.com/user-attachments/assets/8eb82d50-dfbe-49ac-84ce-d03948b79d3a" />

4.

#### *Terminate Instances*

### Deliverable 5:


<img width="366" height="155" alt="Screenshot 2026-03-11 at 5 20 30 PM" src="https://github.com/user-attachments/assets/ae890a39-5acf-41ae-bef8-0ad465884f89" />
