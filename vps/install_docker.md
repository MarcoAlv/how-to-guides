# How to install docker in a VPS

This guide will cover a docker instalation for the most common OS in the market.

## 1. Uninstalling conflicting packages:

Uninstalling the conflicting packages. Depending on the OS, this step may variate.

For CentOS, Fedora and RHEL. The command may look like this, in each case the packages may variate

```bash
sudo dnf remove docker \
                  docker-client \
                  docker-client-latest \
                  docker-common \
                  docker-latest \
                  docker-latest-logrotate \
                  docker-logrotate \
                  docker-engine \
                  docker-selinux \ # Fedora only
                  docker-engine-selinux \ # Fedora only
                  podman \ # RHEL only
                  runc # RHEL only
```

For Debian and Ubuntu we shall use the apt-get package manager.

```bash
for pkg in \
  docker.io \
  docker-doc \
  docker-compose \
  docker-compose-v2 \ # Ubuntu only package
  podman-docker \
  containerd \
  runc
do
  sudo apt-get remove "$pkg"
done
```

The package manager might report you have none of this package installed.

## 2. Installing

For quick develop or testing enviroments debian and ubuntu have an script which might help you to skip this step. If you want a quick way to set it up or a base to create your own script please checkout this link [convenience script](https://docs.docker.com/engine/install/debian/#install-using-the-convenience-script)

### 2.1 Installing latest version

