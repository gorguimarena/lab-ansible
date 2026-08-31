FROM centos:7

# Fix pour CentOS 7 (qui est en fin de vie) pour utiliser vault.centos.org au lieu des miroirs hors ligne
RUN sed -i s/mirror.centos.org/vault.centos.org/g /etc/yum.repos.d/*.repo && \
    sed -i s/^#.*baseurl=http/baseurl=http/g /etc/yum.repos.d/*.repo && \
    sed -i s/^mirrorlist=http/#mirrorlist=http/g /etc/yum.repos.d/*.repo

# Installation du serveur SSH, de sudo et de Python 3 (souvent requis par Ansible)
RUN yum -y update && \
    yum -y install openssh-server sudo python3 && \
    yum clean all

# Génération des clés hôtes SSH
RUN ssh-keygen -A

RUN mkdir -p /root/.ssh
COPY ansible_lab.pub /root/.ssh/authorized_keys

RUN chmod 700 /root/.ssh && \
    chmod 600 /root/.ssh/authorized_keys

# Exposition du port SSH
EXPOSE 22

# Le conteneur reste en cours d'exécution grâce au processus sshd lancé au premier plan (-D)
CMD ["/usr/sbin/sshd", "-D"]
