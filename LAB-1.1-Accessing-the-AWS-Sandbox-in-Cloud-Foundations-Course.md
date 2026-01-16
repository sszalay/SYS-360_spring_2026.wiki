## LAB 1.1 Accessing the AWS Sandbox in Cloud Foundations Course

*"extra information or network diagram"*

## LAB STEPS & DELIVERABLES:

1.

First I went to the invitation email, and clicked `Get Started` then after a created a new account on the next screen.

<img width="650" height="337" alt="{C2C1CAF8-F24C-4454-8AF7-C7954C6A6876}" src="https://github.com/user-attachments/assets/b059e2d8-440f-458c-b9b1-d3ad89ef0696" />


2.

After added all of the AWS courses I was invited to I next select the course titled: `AWS Academy Cloud Foundations`

<img width="643" height="510" alt="{AD901D7D-54B7-4BB4-8CA2-C4E75EF05B37}" src="https://github.com/user-attachments/assets/cd70a23e-48c2-42b2-9874-86bf38b813e6" />


3.

Then once in said course click on `Modules` and then scroll all the way to the bottom where it says `Sandbox Environment`

<img width="425" height="204" alt="{44900300-7D80-4613-B140-081AAA39E4FA}" src="https://github.com/user-attachments/assets/45ea6425-18a0-4a30-a42c-dc42d919341d" />

4.

Then click on it and open it in another window. Accept the terms. Then your screen should look like this.

<img width="1279" height="819" alt="{4BB1AFD4-9FBC-4E9C-B7E7-41A344998E5B}" src="https://github.com/user-attachments/assets/ef35a9e7-3a33-4cab-b179-a6512863fe85" />

5.

Next in the top right corner click the button `Start Lab`. It will then pop saying the lab is being created.

<img width="300" height="94" alt="{07FF4140-2F16-4A4D-8926-6CEAEEC3CD91}" src="https://github.com/user-attachments/assets/8a75b027-6aea-424f-8331-f8dde6aaf1d4" />

<img width="592" height="277" alt="{85199694-EC60-4D11-BE38-01E188979451}" src="https://github.com/user-attachments/assets/eb64f7f2-5e1c-4a95-9d9b-02497cc3b1b1" />

6.

After waiting a little bit it should say `Lab is ready`.

<img width="207" height="58" alt="{E8E9C6EA-722A-4D4E-A6AE-2ADFCC404730}" src="https://github.com/user-attachments/assets/a9aa3aae-19a5-45c6-957b-149a7eb28d3b" />

### Deliverable 1:

For this first deliverable run this command in the terminal:

```
aws sts get-caller-identity
```

<img width="592" height="140" alt="{A9647BBC-0C21-4762-B573-3A58641B8FE1}" src="https://github.com/user-attachments/assets/003de5de-0f1c-4961-a498-74dfabc251c2" />

7.

For the second deliverable in the top right corner click on the button called `AWS`. Then you will be at the `Console Home` screen.

<img width="354" height="75" alt="{32B42CBA-6801-4F0E-BB45-1F37CED855BE}" src="https://github.com/user-attachments/assets/7adfd588-2380-4eb1-a3c8-f979b6c6a729" />

### Deliverable 2:

<img width="1270" height="774" alt="{6EF3F4DE-8822-4CB8-9AB0-55BA0D197FF5}" src="https://github.com/user-attachments/assets/7d23cf67-82d7-44e5-841f-7e6eb055d338" />

8.

Next in the Console Home follow these steps to Launch an EC2 Instance:

* Search EC2 at top
* Go to EC2 Dashboard

<img width="377" height="239" alt="{21D2F31E-54B1-4379-80C1-BEAC86D0551C}" src="https://github.com/user-attachments/assets/b94e51a2-dcda-4d20-8916-9bdba5de3d85" />

* Click on Instances from the side menu

<img width="220" height="360" alt="{CBEA95E2-35AD-48F9-9841-1DF68F4D5D20}" src="https://github.com/user-attachments/assets/5c18a0e4-b51b-4b89-8245-ceab64e465e2" />

* `Launch instances` button will take you to `Launch an Instance` page

<img width="209" height="91" alt="{64423A25-F54E-4400-B2C1-B77DEC646940}" src="https://github.com/user-attachments/assets/0ddb5e93-d7d0-46a0-a5ef-911bfafe2f53" />

* Use your name for the Name field under Name and tags

<img width="276" height="230" alt="{71641AD2-0227-45C3-862B-739CE58D4A9F}" src="https://github.com/user-attachments/assets/b4878d98-106e-4c26-8b09-d0854a0943cf" />

* Other Settings: Amazon Linux, t3.micro free tier, Default key pair (vockey)

<img width="113" height="157" alt="{39FA1CA7-D8E2-4810-9F90-59A7584CB999}" src="https://github.com/user-attachments/assets/44ee504a-90f1-46e8-b0b1-0cf3963a0741" />

<img width="217" height="123" alt="{C20204C5-D705-4D21-A1A7-5E678AD33F9A}" src="https://github.com/user-attachments/assets/fc3de437-665e-44d6-88f6-78bbff10cb19" />

<img width="199" height="186" alt="{5B4C0EEA-132B-4943-AF19-8631E448F14C}" src="https://github.com/user-attachments/assets/0dbde8e9-e650-4666-b751-85d19dc362ed" />

* Create new Security group that allows Inbound SSH for anywhere

<img width="529" height="167" alt="{88FDF11E-6D23-4702-BFE0-6F32A2C4644D}" src="https://github.com/user-attachments/assets/6fa81563-a3eb-4e30-9cfa-b08b302c2304" />

* Launch instance

<img width="217" height="68" alt="{C13276D4-89E2-4C82-AF5D-4AF7329F07AF}" src="https://github.com/user-attachments/assets/fdce60e1-a116-4aa7-a846-beac4447b775" />

* It will take a few minutes to initialize

<img width="251" height="103" alt="{C67DB6AE-8F57-4A13-A2F2-6FFAFE15DC63}" src="https://github.com/user-attachments/assets/e3db0a9b-2108-4b34-b992-9a70d64efa9a" />

<img width="186" height="83" alt="{FC701D77-2260-4D8A-9B47-B20B8D48591E}" src="https://github.com/user-attachments/assets/5910b57a-251b-4435-abde-d19612e3aaf1" />

9.

For deliverable 3 go back to the `Instances` page and take a screen shot of the `EC2` you just made saying running.

### Deliverable 3:

<img width="971" height="59" alt="{2E97CFF7-9AA3-4F3C-9EDD-9C479FBFB178}" src="https://github.com/user-attachments/assets/c5b86dba-2b40-4603-b031-62581f5e6f81" />

10.

Go back to the original terminal screen (before the Console Home) on the left side of the screen read the section called `Accessing EC2 instances`.

<img width="484" height="156" alt="{34AF58D3-5A55-464A-B492-748B148FA237}" src="https://github.com/user-attachments/assets/640be2a1-fc34-4953-b6bf-8e1c95d7e7be" />

11.

Follow these steps for accessing the EC2:

* Click `Details` in the top right then click `show` in the drop down

<img width="184" height="131" alt="{D38D6F82-C756-4F10-BB94-AAFB50993C18}" src="https://github.com/user-attachments/assets/e1952959-3384-4dac-9157-3ee9c0d270df" />

* A Credentials window will pop-up select `Download PEM`

<img width="645" height="552" alt="{423AD839-FE2E-44E4-A59B-7A07770A5CD8}" src="https://github.com/user-attachments/assets/311002d9-4563-48d5-8089-d76ac66aff9b" />

* Then open up Powershell on your host machine and go to the folder where the .pem is located

<img width="639" height="260" alt="{CCD6499C-99C9-4AC4-9E73-74C8268E212E}" src="https://github.com/user-attachments/assets/4da8ab71-0ba0-42a3-9a59-e64e2685d67e" />

* Then make sure that `PuTTY` is installed as we are now following the Linux instructions even though we are on windows

<img width="422" height="418" alt="{E691EA18-31C1-4FB3-950B-8F37FB4FFBC6}" src="https://github.com/user-attachments/assets/96dbf806-db5c-4378-9aa7-e3c02f145617" />

* In PuTTY click the `Connection` tab and set the keepalives to `30`

<img width="445" height="272" alt="{97AEBE8A-D285-4C07-B1CF-09BCCAAD6DE0}" src="https://github.com/user-attachments/assets/cd2ad784-cd8e-49e8-9eae-9688f34965ff" />

* Now go back to the `Session` tab in PuTTY. Back in the EC2 instances page click on the instance then under details should be your IP. And add the IP.

<img width="235" height="79" alt="{4CAEC8CE-F9D0-4E3A-9635-3D7C2EF19DEE}" src="https://github.com/user-attachments/assets/e1d959a4-f709-45f5-8914-0d58ab9edf62" />

* Then in PuTTY go to `Connection > SSH > Auth > Credentials`

<img width="117" height="146" alt="{EF7BEA6E-CB4D-4398-9EE8-C96B8647BCEE}" src="https://github.com/user-attachments/assets/24e25b2d-618a-416c-ac91-35f691ac6813" />

* Under private key file for authentication click `browse`. Then choose the file you downloaded. 

<img width="278" height="50" alt="{FCD94B2B-C3AC-4864-9E73-1F36348FA5EA}" src="https://github.com/user-attachments/assets/2d745051-1ae7-401a-ac33-f66ad4ac4b42" />

* Then click `Open`. And then click `Accept` when the warning pops up. It will then ask you to login so login as `ec2-user`

<img width="143" height="75" alt="{C45CE22B-58C6-42B8-9633-2F9755AAB2DC}" src="https://github.com/user-attachments/assets/cf649b16-48bc-4303-86e8-521b0158f356" />

12.
