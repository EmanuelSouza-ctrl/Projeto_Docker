
FROM nginx:stable

RUN apt-get update && \
    apt-get install -y iputils-ping curl && \
    rm -rf /var/lib/apt/lists/*

RUN printf '%s\n' \
    'worker_processes auto;' \
    'events {' \
    '    worker_connections 1024;' \
    '}' \
    'stream {' \
    '    upstream wordpress {' \
    '        server webserver:80;' \
    '    }' \
    '    server {' \
    '        listen 8080;' \
    '        proxy_pass wordpress;' \
    '    }' \
    '}' > /etc/nginx/nginx.conf

EXPOSE 8080
