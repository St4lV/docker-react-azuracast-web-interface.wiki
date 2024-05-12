# Azuracast Web interface using Docker, NodeJS & React (Tirnatek Radio)

**This project is a *React* Web Interface running on *NodeJS* meant to use *Azuracast* instance services and API.**

## Before running project - Documentations

This project is meant to be run on the same server for both services, using 2 Docker containers :

- **Azuracast container :**
  - Check out this page of documentation : https://www.azuracast.com/docs/getting-started/installation/docker/

- **Node JS container :**
  - Check out this page of documentation : https://hub.docker.com/_/node/
  - React will run with NodeJS inside container no need to install more in order to make this work.
  - Refer "*update-script.sh*" file for commands used to update files used the in docker container.
- Every command i gave here have to be made with a root user or equivalent permissions.

---

## Re-using project for your own usage
Site is available here : https://www.tirnatek.fr

* Install ***node js*** and ***npm*** command

```bash
apt install nodejs
apt -y install nodejs npm 

```
* **Create a new project**

```bash
mkdir /var/project-name
cd /var/project-name
npx create-react-app project-name
```

* **Import project**

Connect in SFTP to your server and upload the project in */var/project-name*.

Permissions issues can deny your ssh user to upload in */var/project-name* if your user is lacking authorizations.

I personally use a script located in */root/* to unzip the .zip of project from */home/user/upload/NodeJS/* to */var/project-name/*.

 * (**Unzip script**)

If you want to use it, make sure unzip is installed by running

```bash
apt install unzip
```
Make sure to replace path with **your actual project path** !
```bash
#!/bin/bash

# Remove old version files

rm -r /var/project-name/

# Uncompress new update

unzip /home/user/upload/NodeJS/project.zip -d /var/

chmod -R +x /var/project-name

cd /var/project-name || exit

#uncomment this line to start web service right after uploading it
#./update-script.sh 
```

* **Adapt the names for your project**

There is mention to my project name mostly in */src/* but you can already change this 3 files :

* Dockerfile
* package.json
* update-script.sh

Once it's done you can safely run
```bash
./update-script.sh
```

* **Cerbot SSL Certificates**

**BEFORE READING THAT CHECK "*[Problems i've encountered you'll probably have too](https://github.com/St4lV/docker-react-azuracast-web-interface/wiki/Installing-the-project#problems-ive-encountered-youll-probably-have-too)*" SECTION FOR NGINX CONFIGURATION**

Make sure you can access your **Azuracast** Instance and the **React UI** via http:// before running **Certbot**.

I personally use Nginx to differenciate web services, so i'm using**Nginx Certbot Plugin** for SSL certificates, you can install it with
```bash
apt install certbot python3-certbot-nginx
certbot --nginx -d example.com -d www.example.com -d radio.example.com
```
After doing this you will easily adapt the **React UI** to your own webradio, please report any issues on this repository.

## Utility scripts

So at this point everything should work, **make sure to run your tests to verify if everything is fine before continuing !!!**

On the infrastructure i use we reboot every day at 4:00AM, but when the server reboot Docker with React UI doesn't start himself, Azuracast updates have to be done manually, domain will expire in 3 months and you'll maybe forget to renew, and so we'll simply use a **crontab** that will run scripts **at reboot** and every **2 months** !

### Crontab configuration:
---

* First run :
```bash
crontab -e
```
* And add this entry :
```bash
@reboot sh /root/start-at-boot.sh
0 0 1 */2 * sh /root/certbotupdate.sh
```
first 0 0 are for minutes and hours, 1 for the first day of the Month, */2 is one time every 2 months, certificates expires at 3, and * is for handle any years.

### Setup start-at-boot.sh:
---

* Create the **/root/start-at-boot.sh**, make sure to replace /root/ by the actual user if you're using this as a super user.
```bash
cd
nano /root/start-at-boot.sh
```
* Now paste this script into the new created **start-at-boot.sh**:
```bash
#!/bin/sh
echo "Initializing services..."
echo "Initializing Azuracast.."
cd /var/azuracast || exit
./update-azuracast.sh
echo "Initializing React UI..."
cd /var/project-name || exit
./update-script.sh 
```
* Don't forget to give perms to your script :
```bash
chmod +x /root/start-at-boot.sh
```

### Setup certbotupdate.sh:
---
* Create the **/root/certbotupdate.sh**, make sure to replace /root/ by the actual user if you're using this as a super user.
```bash
cd
nano certbotupdate.sh
```
* Now paste this script into the new created **certbotupdate.sh**: 
```bash
#!/bin/bash
echo "2" | certbot --nginx -d example.com -d www.example.com -d radio.example.com
```
*(don't forget to replace with your actual domains names matching with your ***enabled nginx conf file !!!***)*

* Don't forget to give perms to your script :

```bash
chmod +x /root/start-at-boot.sh
```

---
## Problems i've encountered you'll probably have too

As said before, i'm using **Nginx** to redirect www.example.com and example.com to **React UI** and radio.example.com to **Azuracast**. If you install it after **Azuracast** you'll probably see **Nginx** unable to start and here is the solution :

When installing **Azuracast** change http port to something else than 80, else it will make conflict with **Nginx**, i've personnaly used 81. If you change the listen port in **Nginx** config files **Certbot** will be unable to create the certificates.

If you already have installed **Azuracast** run this commands and you'll be able to change it while updating your instance !
```bash
cd /var/azuracast/
./docker.sh update
```

Here is my nginx configuration file before certbot :
```nginx
server {
    listen 80;
    server_name example.com www.example.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_redirect off;
    }
}

server {
    listen 80;
    server_name radio.example.com;

    location / {
        proxy_pass http://localhost:81;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_redirect off;
        #Allow to upload files up to 500mo, used for uploading musics on Azuracast Instance.
        client_max_body_size 500m; 
    }
}
```
Make sure to adapt to your case and symlink your file from */etc/nginx/sites-available* to */etc/nginx/sites-enabled*. Check if you can access both via http:// before running **Certbot**.

---

### Next : React UI components details

https://github.com/St4lV/docker-react-azuracast-web-interface/wiki/React-UI

---