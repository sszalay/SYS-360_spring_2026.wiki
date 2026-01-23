## Lab 1.2 AWS Learner Lab Setup


## LAB STEPS & DELIVERABLES:

1.

First I went to the invitation email, and clicked `Get Started` then after a created a new account on the next screen.

<img width="650" height="337" alt="{C2C1CAF8-F24C-4454-8AF7-C7954C6A6876}" src="https://github.com/user-attachments/assets/b059e2d8-440f-458c-b9b1-d3ad89ef0696" />

2.

Once in the AWS Learner Lab Canvas course. Click `Modules` then scroll down until you see `Launch AWS Learner Lab`.

<img width="419" height="165" alt="Screenshot 2026-01-22 at 6 29 12 PM" src="https://github.com/user-attachments/assets/f92cf43a-9bb7-4cf2-9414-8d2044384a17" />

3.

Then click `Start Lab` button in the top right.

<img width="105" height="52" alt="Screenshot 2026-01-22 at 6 32 13 PM" src="https://github.com/user-attachments/assets/6dddf640-4ee7-4b56-8b32-db3aede1f6ff" />

4.

This icon will turn yellow then green when it is done booting.

<img width="57" height="37" alt="Screenshot 2026-01-22 at 6 34 22 PM" src="https://github.com/user-attachments/assets/1fac9694-6cc4-478d-b602-9bd186150cf1" />

<img width="61" height="37" alt="Screenshot 2026-01-22 at 6 36 21 PM" src="https://github.com/user-attachments/assets/ec76c1a6-67ae-42f5-9d69-2fdd04e954f1" />

5.

Once the icon has turned green you can click it to launch the `Console Home`.

<img width="61" height="37" alt="Screenshot 2026-01-22 at 6 36 21 PM" src="https://github.com/user-attachments/assets/ec76c1a6-67ae-42f5-9d69-2fdd04e954f1" />

<img width="650" height="441" alt="Screenshot 2026-01-22 at 6 38 53 PM" src="https://github.com/user-attachments/assets/cd3873fc-09dd-407d-8864-b39814fef0d3" />

6.

Access the `EC2 Console` by typing it in the search bar.

<img width="496" height="180" alt="Screenshot 2026-01-22 at 6 44 25 PM" src="https://github.com/user-attachments/assets/f0ebdb69-ee4f-4d61-85fd-5e7962f797e2" />

7.

Then select `Key Pairs` from the sidebar.

<img width="191" height="195" alt="Screenshot 2026-01-22 at 6 44 47 PM" src="https://github.com/user-attachments/assets/5b16d008-5040-4215-a673-c4569efa75f8" />

8.

Then click on `Create key pair` on the right side. 

<img width="164" height="53" alt="Screenshot 2026-01-22 at 6 45 44 PM" src="https://github.com/user-attachments/assets/acdcbc4e-7e34-4358-8ada-2f241dac976a" />

9.

Then enter in a name for the key pair.

<img width="529" height="97" alt="Screenshot 2026-01-22 at 6 48 52 PM" src="https://github.com/user-attachments/assets/29dc5e31-f339-4846-ad2a-d0d37fc9a85f" />

10.

Then select a file format and hit create. Then save the file in a safe place.

<img width="233" height="132" alt="Screenshot 2026-01-22 at 6 51 59 PM" src="https://github.com/user-attachments/assets/d39095a3-749c-4297-8ef9-87dfa087a1ea" />

11.

If you are on Mac or Linux run this command:

```
chmod 400 my-key-pair.pem
```

12.

### Deliverable 1:

This is a screenshot of the EC2 Console to show that a key pair was created.

<img width="864" height="284" alt="Screenshot 2026-01-23 at 7 59 18 AM" src="https://github.com/user-attachments/assets/2854ec91-43c8-43ea-a2cc-47f99f9ec2e8" />

13.

For this next part you need your local IP address. Once you have it make sure that in the top right the region is set to US-East 1 (N. Virgina). 

<img width="182" height="36" alt="Screenshot 2026-01-23 at 8 03 35 AM" src="https://github.com/user-attachments/assets/7845292e-4d54-4d7c-86bb-af4f48be2ac8" />

14.

Then under Network & Security select `Security Groups`.

<img width="191" height="67" alt="Screenshot 2026-01-23 at 8 05 10 AM" src="https://github.com/user-attachments/assets/f57ae95c-5dbe-474b-ab80-6ecb69f070d2" />

15.

Then click `Create Security Group` and then fill it with this:

```
Enter a name for the new security group and a description. Use a name that is easy for you to remember, such as your user name, followed by _SG_, plus the Region name. For example, me_SG_uswest2.
```

16.

Under the VPC section just select your default region.

<img width="159" height="112" alt="Screenshot 2026-01-23 at 8 10 04 AM" src="https://github.com/user-attachments/assets/8015f221-58af-450e-a4f8-31719a371ba8" />

17.

Now to add new inbound rules click `Add Rules`.

<img width="309" height="163" alt="Screenshot 2026-01-23 at 8 10 48 AM" src="https://github.com/user-attachments/assets/ed49c0ed-5356-48d7-a280-ed811b403bf1" />

Choose HTTP from the Type list, and make sure that Source is set to Anywhere.

<img width="904" height="110" alt="Screenshot 2026-01-23 at 8 12 03 AM" src="https://github.com/user-attachments/assets/3b10836e-3407-4006-b70d-3249f1dcadb7" />


Choose `HTTPS` from the Type list, and make sure that Source is set to Anywhere.

<img width="834" height="127" alt="Screenshot 2026-01-23 at 8 12 50 AM" src="https://github.com/user-attachments/assets/32caec80-1946-4278-be9b-a72128fb3db4" />

Choose SSH from the Type list. In the Source box choose My IP. Then hit create.

<img width="813" height="118" alt="Screenshot 2026-01-23 at 8 14 03 AM" src="https://github.com/user-attachments/assets/8bd7a35f-ccd9-4c4d-b454-2fad6bb77e1a" />

18.

### Deliverable 2:

Screenshot of the successful creation of the security group.

<img width="631" height="236" alt="Screenshot 2026-01-23 at 8 15 49 AM" src="https://github.com/user-attachments/assets/6433c84b-a940-4054-a283-fb6a7e66e153" />

