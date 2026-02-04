Troubleshooting File Permissions Lab 

 

Overview 

In this lab, I worked with Linux file permissions, user accounts, and Sudo privileges. The goal was to create a file as the root user, attempt to access it as regular users, and troubleshoot why certain users could or couldn’t edit the file. This helped me understand how file permissions, directory permissions, and Sudo access interacted in a real Linux environment. 

Objectives 

Create and manage users in Linux 

Understand file permissions (chmod) and ownership  

Learn how directory permissions affect file access  

Add users to the Sudo group 

Use Sudo to access restricted files 

Troubleshoot “permission denied errors 

Process 

Logged in as root and created a file inside the /root directory. 

Switched to a normal user and attempted to access the file, which resulted in “permission denied” errors. 

Use Sudo nano to edit the file as a non-root user and confirm that sudo bypassed directory restrictions. 

Created a new user named Linda, set her password, and added her to the Sudo group. 

Verified that Linda could use sudo nano to edit the file inside /root.   

Changed the file permissions to 777 to allow full access and observed that directory restrictions still prevented normal users from accessing the file without Sudo. 

Created another user named Tim, added him to the Sudo group, and confirmed he could access the file using Sudo. 

Key Commands Used 

useradd –m username –s /bin/bash 

Passwd username 

adduser username Sudo 

chmod 777 filename.txt 

Sudo nano filename.txt 

Su – username 

What I learned 

chmod 777 opens the file to everyone, but directory permissions still control access. 

Files inside /root cannot be accessed by normal users, even with 777 permissions. 

Only users in the sudo group can bypass directory restrictions using sudo 

Sudo requires a password because it temporarily elevates a user to root. 

File permissions and directory permissions are separate systems that work together. 

Group membership changes do not apply until the user logs out and back in or uses su -. 

Real-World Relevance 

This lab taught me how Linux handles access control, which is essential for IT support, system administration, and cybersecurity. Understanding how permissions and Sudo work helps prevent misconfiguration, troubleshoot access issues, and maintain secure systems. 
