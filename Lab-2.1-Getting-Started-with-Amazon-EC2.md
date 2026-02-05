## LAB NAME:

*"extra information or network diagram"*

## LAB STEPS & DELIVERABLES:

1.

Goto the Learner Lab and start it.

<img width="81" height="59" alt="{8E5FF791-BD42-4530-AD5F-C439E8CC616E}" src="https://github.com/user-attachments/assets/4e13a12d-c8c6-4fcb-8bdc-f863524d6320" />

2.

Then navigate to the EC2 console.

<img width="141" height="111" alt="{4277DC3E-BE50-40B0-9CA4-05873A91BE55}" src="https://github.com/user-attachments/assets/7dd83b82-1215-4c1a-8f14-9264aac3ad94" />

3.

Then click on launch instance.

<img width="145" height="85" alt="{969F57BB-6A98-4985-9296-BA0B7A942442}" src="https://github.com/user-attachments/assets/552ce307-f6e1-42df-8089-f55e37be7791" />

4.

Choose `t3.micro` as it is the default and free option.

<img width="779" height="69" alt="{CFBEFB70-1275-4703-8548-35D3E15C4283}" src="https://github.com/user-attachments/assets/0b2ff8be-6d77-4c64-8aeb-f31ae59e88f9" />

5.

For this next part you need to have a key pair to continue. For us we can just us the key pair from lab 1.2. Then you can launch the instance.

<img width="336" height="124" alt="{D8376A86-9CFE-4B7B-9B2F-12D0F6CEA147}" src="https://github.com/user-attachments/assets/cf01e9a7-e539-4bb0-8174-446ab87307b2" />

<img width="222" height="70" alt="{7CBB56C5-800B-45A7-B5F0-DA595CDF61CF}" src="https://github.com/user-attachments/assets/7aba456e-fd4c-47dc-8ec9-f6bfa28dc9af" />

6.

Then select view all instances.

<img width="175" height="45" alt="{8C133B4C-5687-4A81-AF85-B32C0E488803}" src="https://github.com/user-attachments/assets/ded92a58-9fe5-4eda-bfca-015ab5cc300c" />

7.

The click on the instance ID.

<img width="161" height="93" alt="{71C5C9B6-948D-4E00-9083-308B61E06B6A}" src="https://github.com/user-attachments/assets/1f6cfdb0-87a2-4974-9472-e1ee66896db0" />

8.

Then in the top right go to `Actions > Security > Change security groups`

<img width="481" height="278" alt="{51A01F6E-29CF-49D7-96A8-6CD4E980843C}" src="https://github.com/user-attachments/assets/c963e9bd-677c-4572-89e7-a61ab1169b8e" />

9.

Then select the security group from lab 1.2

<img width="311" height="42" alt="{EDD8DD86-32D0-4487-9210-E19770351F87}" src="https://github.com/user-attachments/assets/0e08da7b-e74d-4603-b4b6-e5516dd3437f" />

10.

Then remove the default security group and save.

<img width="263" height="66" alt="{04DAA295-B77D-4F90-8740-F26322A2B34B}" src="https://github.com/user-attachments/assets/3501270e-49d8-4a09-875a-dbfc0c82ccf8" />

11.

### Deliverable 1:

Screenshot of the instance running.

<img width="384" height="118" alt="{0E70FFCC-B122-47A1-8F45-C7799D83850D}" src="https://github.com/user-attachments/assets/d5ad9734-8adc-4825-b272-17b73efc2452" />

12.

### Deliverable 2:

Screenshot of the successful connection to the new instance. Here is the full command I ran to connect.

```
ssh -i /path/to/file.pem ec2-user@public-dns-of-instance
```

<img width="839" height="482" alt="Screenshot 2026-02-05 at 1 08 20 PM" src="https://github.com/user-attachments/assets/b475d51c-2190-43b3-9bfa-32cb4e4e22d6" />

13.

Now to terminate the instance. Make sure you are in the `EC2 Console`. Go to `Instances/Instance State/Terminate`. Then Click terminate again.

<img width="244" height="202" alt="Screenshot 2026-02-05 at 1 12 42 PM" src="https://github.com/user-attachments/assets/ffb247bd-8a8f-4905-a37c-695484c2e915" />

14.

### Deliverable 3:

Successful termination of the instance.

<img width="494" height="56" alt="Screenshot 2026-02-05 at 1 14 27 PM" src="https://github.com/user-attachments/assets/c6499b99-f531-4d42-919d-0e722f497590" />

<img width="500" height="144" alt="Screenshot 2026-02-05 at 1 15 34 PM" src="https://github.com/user-attachments/assets/94592774-09a3-409c-a338-043c5631bc1a" />


