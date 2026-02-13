## Lab 2.2 EC2 Web Server

## LAB STEPS & DELIVERABLES:

1.

Navigate to the EC2 Console and launch a new instance.

<img width="539" height="207" alt="Screenshot 2026-02-12 at 11 43 39 AM" src="https://github.com/user-attachments/assets/9db72a1a-2084-42e4-bee4-559b220604d2" />

2.

Don't forget to select your key pair when making the new instance.

<img width="363" height="162" alt="Screenshot 2026-02-12 at 11 47 45 AM" src="https://github.com/user-attachments/assets/8c355d75-99ef-4b33-a9ff-dc7c34635775" />

3.

Also if you forgot to select your security group in the instance creation make sure to do it now.

<img width="474" height="310" alt="Screenshot 2026-02-12 at 11 52 28 AM" src="https://github.com/user-attachments/assets/4b7f4a6d-1242-4085-b243-3564ca93f05f" />

4.

Then once all of the status checks have passed on the new instance you can connect to it with this command:

```
ssh -i /path/to/file.pem ec2-user@public-dns-of-instance
```

Then you will see this screen.

<img width="955" height="523" alt="Screenshot 2026-02-12 at 11 57 22 AM" src="https://github.com/user-attachments/assets/db49c63c-f87f-47ab-a461-ebb77e230af6" />

5.

Now to install the web service we run this command.

```
sudo yum install httpd -y
```

<img width="447" height="66" alt="Screenshot 2026-02-12 at 12 01 56 PM" src="https://github.com/user-attachments/assets/3314ed25-5bab-4452-b303-1f8416066dba" />

Next run these commands to start and enable the service.

```
sudo systemctl start httpd
sudo systemctl enable httpd
sudo systemctl status httpd
```

Status should look like this.

<img width="963" height="533" alt="Screenshot 2026-02-12 at 12 04 19 PM" src="https://github.com/user-attachments/assets/814ae6fc-f622-4e9b-97c1-0a15abb73ba4" />

6.

### Deliverable 1:

Type the IP address of the instance in a browser window.

*I couldn't connect to the web server on the browser*

*Tried orginally on my own computer then re tried everything on a lab computer but still didn't work as I could not install PuTTY on the lab computers.*

Try again but make sure that you have firewall rules for http






