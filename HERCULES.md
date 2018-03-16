# [HERCULES](https://www.pragathin.com/42-cadet/hercules)
The 12 Labours of Hercules, an introductory networking project for 42US.

### 00: Nemean Lion
In a virtual machine running the latest stable release of Debian, write a script to change the default ssh port to something hidden.
My script installs OpenSSH server tools, searches the sshd configuration file for the default port number, and replaces it with a more obscure valid port number.

### 01: Lernaean Hydra
Write a functional server in C, which "once started would answer a ping with two pong" (open to interpretation).

### 02: Ceryneian Hind
Using the 42 API and any language you want, write a program to find the location of other users in the lab at 42US.
Write a script that takes a text file as a parameter with one login per line and returns the location of each person. Handle the errors and absent locations very carefully and logically.

### 03: Erymanthian Boar
Write a small shell script that when you run it will execute its code on the upcoming 21st of December at 8:42am. The content of the script can be anything you want. Note: cron is recurring, look for a command that is executed once at a specified time.