FROM ubuntu:bionic

RUN apt-get update && \
    apt-get install -y \
      sudo tmux screen emacs git gdb net-tools psmisc \
      build-essential autoconf g++ \
      libssl-dev zlib1g-dev

ARG UID=1000

# Create a non-root user account to build openssh-server.
RUN adduser hal --disabled-password --uid $UID

# Grant the 'hal' user sudo access. This is not used for the demo,
# but it is often handy for installing extra packages.
RUN adduser hal sudo
RUN echo "hal:x" | chpasswd

# Create the sshd user
RUN mkdir /var/empty && \
    chown root:sys /var/empty && \
    chmod 755 /var/empty && \
    groupadd sshd && \
    useradd -g sshd -c 'sshd privsep' -d /var/empty -s /bin/false sshd

# Switch over to the 'hal' user, since root access is no longer required
USER hal
WORKDIR /home/hal

# Clone openssh, insert some malicious code, and built it.
RUN git clone https://github.com/djmdjm/openssh-portable-wip.git openssh-portable && \
    cd openssh-portable && \
    git checkout systemd-socket-activation && \
    autoreconf && \
    ./configure && \
    make

RUN mkdir /home/hal/.ssh
RUN chmod 700 /home/hal/.ssh
# Install openssh.
USER root
RUN cd /home/hal/openssh-portable && make install

RUN ssh-keygen -A -v -f /
RUN chmod 666 /usr/local/etc/ssh_host_*_key
USER hal