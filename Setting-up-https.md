### Point your domain to your VPS (DNS Setup)
- Log in to the domain registrar where you purchased pharma-connect.in.
- Navigate to the DNS Management or Name Servers section.\
- Create an A Record with the Host/Name set to @ (or leave it blank) and the Value set to your VPS's public IP address.
- Create a second A Record with the Host/Name set to www and the Value set to your VPS's public IP address.

How to verify: Open a terminal on your personal computer and run ping pharma-connect.in. If it outputs your VPS IP address, the DNS changes have taken effect (this can take anywhere from 5 minutes to a few hours).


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

### Obtain SSL Certificate for the Subdomain

Run Certbot to generate the SSL certificate and automatically update your Nginx configuration for dev.app.pharma-connect.in:
```
sudo certbot --nginx -d dev.app.pharma-connect.in
```
