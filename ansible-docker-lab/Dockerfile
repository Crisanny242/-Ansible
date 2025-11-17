# Dockerfile - Ubuntu 22.04 con SSH, usuario ansible, sudo sin password y python
FROM ubuntu:22.04

ENV DEBIAN_FRONTEND=noninteractive

# Instalar openssh-server, sudo y python3
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
      openssh-server \
      sudo \
      ca-certificates \
      curl \
      wget \
      gnupg \
      python3 \
      python3-distutils \
      iproute2 \
      less && \
    rm -rf /var/lib/apt/lists/*

# Crear directorio para sshd
RUN mkdir /var/run/sshd

# Crear usuario 'ansible' con password 'ansible' y darle sudo sin password
RUN useradd -m -s /bin/bash ansible && \
    echo "ansible:ansible" | chpasswd && \
    usermod -aG sudo ansible && \
    echo "ansible ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/ansible && \
    chmod 0440 /etc/sudoers.d/ansible

# Permitir login por contraseña por SSH
RUN sed -i 's/#PasswordAuthentication yes/PasswordAuthentication yes/' /etc/ssh/sshd_config || true
RUN sed -i 's/PasswordAuthentication no/PasswordAuthentication yes/' /etc/ssh/sshd_config || true
RUN sed -i 's/#PermitRootLogin prohibit-password/PermitRootLogin yes/' /etc/ssh/sshd_config || true

# Asegurar que /usr/bin/python existe (evita problemas)
RUN ln -s /usr/bin/python3 /usr/bin/python || true

# Exponer puerto SSH
EXPOSE 22

HEALTHCHECK --interval=10s --timeout=3s --start-period=5s --retries=3 \
  CMD ss -tnlp | grep sshd || exit 1

CMD ["/usr/sbin/sshd", "-D"]
