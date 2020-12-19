Amazon linux 2

```
sudo amazon-linux-extras install epel -y
sudo yum-config-manager --enable epel

sudo yum install -y certbot python2-certbot-nginx
sudo certbot --nginx

sudo certbot renew
```