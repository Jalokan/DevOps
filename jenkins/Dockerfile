FROM jenkins/jenkins:lts-jdk21

USER root
# Ansible внутри образа Jenkins (плагину нужен ansible-playbook в PATH)
RUN apt-get update \
 && apt-get install -y --no-install-recommends python3 python3-pip python3-venv openssh-client git sshpass \
 && rm -rf /var/lib/apt/lists/*
RUN python3 -m venv /opt/ansible \
 && /opt/ansible/bin/pip install --no-cache-dir ansible \
 && ln -s /opt/ansible/bin/ansible* /usr/local/bin/

USER jenkins
# Плагины Jenkins (в том числе Ansible)
COPY --chown=jenkins:jenkins plugins.txt /usr/share/jenkins/ref/plugins.txt
RUN jenkins-plugin-cli -f /usr/share/jenkins/ref/plugins.txt
