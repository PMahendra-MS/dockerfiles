FROM almalinux:9
RUN dnf install nginx -y
RUN rm -rf /usr/share/nginx/html/*
COPY qi/ /user/share/nginx/
CMD ["nginx", "-g", "daemon off;"]
