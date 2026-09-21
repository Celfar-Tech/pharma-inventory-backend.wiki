## Setting up https in Node.js App

### Start the app on pm2
```
sudo npm install -g pm2
pm2 start server.js --name "pharma-backend"
pm2 save
pm2 startup
```

### Install Nginx
```
sudo apt update
sudo apt install nginx -y
```

### Configure Nginx as a Reverse Proxy

```
touch /etc/nginx/sites-available/dev.api.pharma-connect.in
```
Following that paste the following block into the file. Crucially, change 3000 to the actual port your Node app is using:

```
server {
    listen 80;
    server_name pharma-connect.in www.pharma-connect.in;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

Enable the configuration by creating a symbolic link to the sites-enabled directory:
`sudo ln -s /etc/nginx/sites-available/dev.api.pharma-connect.in /etc/nginx/sites-enabled/`

Test and Restart
```
sudo nginx -t
sudo systemctl restart nginx
```
