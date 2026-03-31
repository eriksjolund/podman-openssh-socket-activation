# podman-openssh-socket-activation

Demo of how to run socket-activated sshd with Podman. Source IP address is preserved. `Network=none` is possible. Very experimental.

> [!WARNING]  
> This is just an experiment

There is a git branch named _systemd-socket-activation_

https://github.com/djmdjm/openssh-portable-wip/tree/systemd-socket-activation

(see also https://github.com/djmdjm/openssh-portable-wip/pull/7)

Build a container image from the source code and run sshd with rootless podman + quadlet + systemd socket activation.

status: very experimental

1. Clone repo
   ```
   git clone https://github.com/eriksjolund/podman-openssh-socket-activation.git
   ```
2. Change directory
   ```
   cd podman-openssh-socket-activation
   ```
3. Build container image
   ```
   podman build -t sshd server/
   ```
4. Create directories
   ```
   mkdir -p ~/.config/systemd/user
   mkdir -p ~/.config/containers/systemd
   ```
5. Install container unit file (quadlet file)
   ```
   cp sshd.container ~/.config/containers/systemd/
   ```
6. Install socket unit file
   ```
   cp sshd.socket ~/.config/systemd/user/
   ```
7. Create directory
   ```
   mkdir ~/test
   ```
8. Create key pair
   ```
   ssh-keygen -t ed25519 -f ~/test/test
   ```
9. Reload the systemd user manager
   ```
   systemctl --user daemon-reload
   ```
10. Start the sshd socket unit
    ```
    systemctl --user start sshd.socket
    ```
11. Log in to the sshd server
    ```
    ssh -p 2222 -i ~/test/test -v hal@127.0.0.1
    ```
    The following output is printed
    ```
    The authenticity of host '[127.0.0.1]:2222 ([127.0.0.1]:2222)' can't be established.
    ED25519 key fingerprint is: SHA256:CZHvs8j2hsKBMxtvnQXx0Qto3MjF1eeUazvkH0Szxg8
    This key is not known by any other names.
    Are you sure you want to continue connecting (yes/no/[fingerprint])? 
    ```
    Type `yes` and press enter. The following output is printed.
    ```
    Warning: Permanently added '[127.0.0.1]:2222' (ED25519) to the list of known hosts.
    To run a command as administrator (user "root"), use "sudo <command>".
    See "man sudo_root" for details.
    
    hal@d6bb1955e2c0:~$
    ```
12. Log out
    ```
    exit
    ```
    The following output is printed
    ```
    logout
    Connection to 127.0.0.1 closed.
    ```


### Discussion

Note that the file _sshd.container_ has the configuration line

```
Network=none
```

This improves security. For details, see the blog post
[_How to limit container privilege with socket activation_](https://www.redhat.com/sysadmin/socket-activation-podman)

If you want to log in to sshd and then access the internet, you need to remove the line `Network=none`

### Troubleshooting

If you see a warning message similar to this

```
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
Someone could be eavesdropping on you right now (man-in-the-middle attack)!
It is also possible that a host key has just been changed.
The fingerprint for the ED25519 key sent by the remote host is
SHA256:oIfXR9cbqa52KNyAiGvw3kakTdx/Q9C32YmLzvKotoE.
Please contact your system administrator.
Add correct host key in /home/myuser/.ssh/known_hosts to get rid of this message.
Offending ECDSA key in /home/myuser/.ssh/known_hosts:3
Host key for [127.0.0.1]:2222 has changed and you have requested strict checking.
Host key verification failed.
```

when running the command

```
ssh -p 2222 -i ~/test/test -v hal@127.0.0.1
```

then you need to remove the offending key by running

```
ssh-keygen -R "[127.0.0.1]:2222"
```

Another way to solve the problem is adding `-o NoHostAuthenticationForLocalhost=yes`

In other words, use

```
ssh -p 2222 -o NoHostAuthenticationForLocalhost=yes -i ~/test/test -v hal@127.0.0.1
```
