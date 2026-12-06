FROM almalinux:9
RUN dnf install nginx -y
RUN rm -rf /usr/share/nginx/html/*
ONBUILD COPY /f/Project Folder/repos/docker_files/COPY/qi/*html /usr/share/nginx/html/
CMD [ "nginx","-g","daemon off;" ]
