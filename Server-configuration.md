## Nginx configuration

Replace **PORT** by your port

```
location / {
        proxy_pass http://localhost:PORT;

        proxy_read_timeout 86400s;
        proxy_send_timeout 86400s;

        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
}
```
