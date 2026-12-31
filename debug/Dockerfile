FROM almalinux:9
RUN dnf install telnet net-tools iputils -y bind-utils
RUN useradd roboshop
USER roboshop
CMD ["sleep","10000"]