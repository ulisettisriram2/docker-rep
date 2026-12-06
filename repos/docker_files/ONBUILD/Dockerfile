FROM almalinux:9
RUN dnf install nginx -y
RUN rm -rf /usr/share/nginx/html/*
ONBUILD COPY F:\"Project Folder"\repos\docker_files\COPY\qi 
CMD [ "nginx","-g","daemon off;" ]
