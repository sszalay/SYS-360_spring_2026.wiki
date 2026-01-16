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

<img width="377" height="239" alt="{21D2F31E-54B1-4379-80C1-BEAC86D0551C}" src="https://github.com/user-attachments/assets/b94e51a2-dcda-4d20-8916-9bdba5de3d85" />

* Go to EC2 Dashboard
* Click on Instances from the side menu
* `Launch instances` button will take you to `Launch an Instance` page
* Use your name for the Name field under Name and tags
* Other Settings: Amazon Linux, t3.micro free tier, Default key pair (vockey)
* Create new Security group that allows Inbound SSH for anywhere
* Launch instance
* It will take a few minutes to initialize

9.
