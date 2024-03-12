# Hosting a Static Site with Nginx Web Server

This guide explains how to install and configure an Nginx web server to host a static site.

## 1. Install Nginx
To install Nginx, run the following command:
```bash
sudo apt install nginx 
```

## 2. Disable Apache (If Necessary)
After installing Nginx, in some cases, you have to stop and disable Apache in order for Nginx to use port `80`:
```bash
sudo systemctl stop apache2
sudo systemctl disable apache2
```

## 3. Start and Enable Nginx
Then start and enable Nginx to run on boot:
```bash
sudo systemctl start nginx
sudo systemctl enable nginx
```

## 4. Open Firewall Port 80
Make sure to open port `80` to be able to access the site on a web browser:
```bash
sudo ufw allow 80/tcp
```

## 5. Prepare the Project Directory
Now create a folder in `/var/www/` and copy your source code in:
```bash
sudo mkdir -p /var/www/docs-portal
```

## 6. Configure Nginx
Next, create a file in `/etc/nginx/sites-available/`. This is the storage folder for all your site configuration files (preferably use the folder name of your static site for the directory to remain organized).
```bash
sudo nano /etc/nginx/sites-available/docs-portal
```

The contents of the configuration file should be as follows:
```nginx
server {
    listen 80;
    server_name <public_server_ip> localhost;

    root /var/www/docs-portal;
    index index.html;

    location / {
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        try_files $uri $uri/ /index.html;
    }
}
```

## 7. Enable the Configuration
Now symlink the config file from `sites-available` to `sites-enabled` for Nginx to read the configs:
```bash
sudo ln -s /etc/nginx/sites-available/docs-portal /etc/nginx/sites-enabled/
```

## 8. Set File Permissions
Make sure the file permissions are correct:
```bash
sudo chown -R $USER:www-data /var/www/docs-portal
sudo chmod -R 755 /var/www/docs-portal
```

## 9. Restart Nginx
Confirm settings and reload Nginx to use the newly created config file:
```bash
sudo nginx -t
sudo systemctl reload nginx
```

## 10. Access the Site 
To access the site, visit:
`http://localhost` or `http://<public_server_ip>`
