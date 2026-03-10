## Lab 3.1 AWS with CLI

## LAB STEPS & DELIVERABLES:

1.

#### *Install AWS CLI*

Follow the link to install AWS CLI. I'm on mac so ran these commands:

Run this first:
```
curl "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o "AWSCLIV2.pkg"
```

Then this:
```
sudo installer -pkg ./AWSCLIV2.pkg -target /
```

After to make sure it works run these:
```
which aws
aws --version
```

2.

#### *Configure AWS CLI*

Goto AWS details:

<img width="111" height="54" alt="Screenshot 2026-03-10 at 4 45 08 PM" src="https://github.com/user-attachments/assets/963538f9-b84b-422b-8d67-74ecb70c5659" />

Click Show:

<img width="159" height="54" alt="Screenshot 2026-03-10 at 4 45 18 PM" src="https://github.com/user-attachments/assets/8e74d898-e352-4530-9a13-b02c277a4679" />

Then it will display the `access key, secret key, and session token`

<img width="417" height="503" alt="Screenshot 2026-03-10 at 4 46 09 PM" src="https://github.com/user-attachments/assets/f909cad2-db57-4ed3-ba3a-701d34e29b81" />

Next in the terminal i ran:

```
aws configure
```

This command will ask for a bunch of information. You can just put whatever you want for now. Now the `.aws` folder show be made. Now we can edit the credentials file.

Paste in the info from the AWS Console.

<img width="595" height="547" alt="Screenshot 2026-03-10 at 4 55 03 PM" src="https://github.com/user-attachments/assets/8f7d733d-291d-49db-9c64-799b952d6b22" />

Then make sure that the `config` file looks like this:

<img width="620" height="537" alt="Screenshot 2026-03-10 at 4 57 13 PM" src="https://github.com/user-attachments/assets/ea19abbc-6c5f-4656-bec9-8ff347bcfa4f" />

3.

#### *Launch an AWS Instance*

Next to launch an instance from the CLI you need these pieces of info:

* AMI ID
* Security Group
* Key Pair Name

Then put it together like this:

```
aws ec2 run-instances --image-id ami-02dfbd4ff395f2a1b --count 1 --instance-type t3.micro --key-name newKey --security-groups scott_SG_us-east-1 --region us-east-1
```

When you get this kind of output that means it worked:

### Deliverable 1:

<img width="448" height="280" alt="Screenshot 2026-03-10 at 5 29 48 PM" src="https://github.com/user-attachments/assets/e7a26442-8e66-4afc-93f6-83da09bb4582" />

4.

#### *Connect to Instance*

You can run this command to get the *Public IP* and *Public DNS*:

```
aws ec2 describe-instances
```

Then use ssh to connnect:

```
ssh -i newKey.pem ec2-user@ec2-3-228-217-140.compute-1.amazonaws.com
```

### Deliverable 2:

If it didn't work make sure you have correct permissions on the key file.

<img width="564" height="495" alt="Screenshot 2026-03-10 at 5 37 17 PM" src="https://github.com/user-attachments/assets/a5626337-f64f-44a6-96d2-d53706a561e7" />

5.

#### *Terminate your Instance*

Run this command to get your instance id:

```
aws ec2 describe-instances
```

Then run this command with your instance id:

```
﻿﻿aws ec2 terminate-instances --instance-ids i-003e0b320c310d349
```

### Deliverable 3:

<img width="1456" height="195" alt="Screenshot 2026-03-10 at 5 41 50 PM" src="https://github.com/user-attachments/assets/4c45b7f5-46f4-4193-9fe0-237dcb9b3edb" />




