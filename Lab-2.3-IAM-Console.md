## Lab 2.3 IAM Console

<img width="660" height="440" alt="image" src="https://github.com/user-attachments/assets/9e592203-16fb-40ac-9556-85104a3b8e4f" />

## LAB STEPS & DELIVERABLES:

## Task 1:

1.

To start this lab it was located here: `Cloud Foundations Course > Modules > Module 4 > Lab - 1 Introduction to AWS IAM`. Start the lab just like in previous labs. Then goto `IAM > Users`

<img width="317" height="187" alt="{B92915FD-44E3-45D7-AA2C-6541A62944A2}" src="https://github.com/user-attachments/assets/1f6303ec-58de-4f0e-a3a9-4d1c852cebbe" />

2.

Then click on `user-1`. Notice that under the Permissions and Groups tabs that `user-1` has no permissions and is not a part of any groups. But, has an assigned `Console Password` under the Security Credentials tab.

<img width="349" height="326" alt="{7F318E99-33C6-4C01-B7B6-9FE3B819C6D7}" src="https://github.com/user-attachments/assets/ffa8f93e-6da8-413c-96fa-0ee218f53b59" />

3.

Then on the left select `User Groups`. Then select the `EC2-Support` group, and then the Permissions tab.

<img width="316" height="323" alt="{60FC1D7A-0033-4A23-BDFF-4F9DBEA8FFED}" src="https://github.com/user-attachments/assets/ea8a74fb-4630-4d08-beb1-0811f2728314" />

<img width="401" height="512" alt="{CB4E176F-A92C-4F58-804C-C031B8C1F051}" src="https://github.com/user-attachments/assets/40185208-3a36-45f0-9ea4-dd98ed9be189" />

4.

You can press the `+` next to the policy to view its details.

<img width="485" height="448" alt="{A0BF889D-083D-479F-B2AB-3C669EF2E242}" src="https://github.com/user-attachments/assets/40e64f4f-0c01-4dc9-ae5a-1be445f5c380" />

5.

Go back to the `User Groups` page, and choose the `S3-Support` group and choose the Permissions tab to view the policy details.

<img width="469" height="782" alt="{B9D60A50-5739-471F-B269-F95341EEBC34}" src="https://github.com/user-attachments/assets/88f635d5-0a60-4c96-8a28-afac099d3532" />

6.

Now again do the same thing with the `EC2-Admin` group.

<img width="417" height="708" alt="{66FA9F0E-9B32-4861-9C57-C462BCB685D3}" src="https://github.com/user-attachments/assets/4211fe48-959f-48d1-b0a8-bf1b917f0a0b" />

## Task 2:

#### *Add user-1 to the S3-Support Group*

7.

Go to: `User Groups > S3-Support > Users > Add Users`. Then select `user-1` and `Add user`. 

<img width="1648" height="213" alt="{B6814DEA-48A0-4390-93A3-68BB198A4689}" src="https://github.com/user-attachments/assets/e5b61298-c08e-40ca-8554-38cd9e465795" />

#### *Add user-2 to the EC2-Support Group*

8.

Follow the same steps as the last user to add `user-2` to the `EC2-Support` Group.

<img width="268" height="478" alt="{F08CA091-7B5D-44E5-9320-BEA973000415}" src="https://github.com/user-attachments/assets/51ff5f6e-ea7e-40f8-bb03-0759ed114f69" />

#### *Add user-3 to the EC2-Admin Group*

9.

Follow the same steps as the last user to add `user-3` to the `EC2-Admin` Group.

<img width="204" height="463" alt="{FC9D0523-34CC-47F2-9CD6-9436B37BEB4C}" src="https://github.com/user-attachments/assets/79031df6-d7b6-45d3-8594-6d52148bce6d" />

## Task 3:

10.

On the left side choose `Dashboard`. A Sign-in URL for IAM users in this account link is displayed on the right. It will look similar to: `https://123456789012.signin.aws.amazon.com/console`. Copy your Sign-in URL and paste into a new incognito browser window.

<img width="365" height="248" alt="{60DECDED-1948-4C71-9ABC-313B8131F37C}" src="https://github.com/user-attachments/assets/d4b79587-3356-4dd2-8c2c-471bb45a6851" />

<img width="440" height="483" alt="{9E8E64AD-EBA9-4689-81ED-B01939390C31}" src="https://github.com/user-attachments/assets/35d3623b-60f7-4c3b-91c8-7c6399b1f88c" />

11.

Next sign in as `user-1` with these creds.

```
user-1
Lab-Password1
```

12.

Navigate to the `S3 Console` and click on the bucker `user-1` has access to.

### Deliverable 1:

<img width="440" height="483" alt="{9E8E64AD-EBA9-4689-81ED-B01939390C31}" src="https://github.com/user-attachments/assets/26bae2d9-d80a-4392-9fc5-b399b94e6ee9" />

13.

If you navigate to the `EC2 Console` you will notice that `user-1` does not have access.

<img width="1074" height="89" alt="{4E4114EF-76CA-4F39-A8EF-0C28A216B5EF}" src="https://github.com/user-attachments/assets/99a16c1a-6dd7-4c9f-955b-a8cb1a276478" />

14.

Next sign out `user-1` and repaste and search the sign-in url in a private browser window. This time logging in as `user-2`.

```
user-2
Lab-Password2
```

15.

Navigate to the `EC2 Console` and go to `Instances`. If you don't see anything there make sure that the region is set correctly (N. Virginia).

### Deliverable 2:

<img width="865" height="227" alt="{CB208608-2763-4A66-8456-697429F66A32}" src="https://github.com/user-attachments/assets/c17be746-bd76-4367-bd8d-bb0a164b9c8e" />

16.

Notice that if you try to stop an instance it will fail because `user-2` does not have the permissions to.

<img width="812" height="288" alt="{E8EA7E03-1A9C-4163-947A-9442EFB221B5}" src="https://github.com/user-attachments/assets/00c2cffe-0239-4a29-988a-18372c483212" />

17.

Now once again log out `user-2` and log in as `user-3`.

```
user-3
Lab-Password3
```

18.

Now try to stop an instance again. This time it works because `user-3` has the permissions to do so.

### Deliverable 3:

<img width="426" height="54" alt="{C15DF813-B5F1-4B2E-8024-340F1E44DF2A}" src="https://github.com/user-attachments/assets/ba80739f-a78e-405d-b65a-f7eb499c1088" />

<img width="526" height="79" alt="{F1B7DFB5-CDFF-41B3-9A4C-7AB9D873DD50}" src="https://github.com/user-attachments/assets/afc2f24e-a4c0-4195-aca3-a9215dbfaf30" />

