# What parts of my tor relay configuration/operation does this ansible role cover?
tldr: everything is taken care of (except on FreeBSD it requires you to install tor 0.2.7.x manually)
 
* Installation 
 * Linux
   * enables torproject.org's repository
    * Ubuntu: takes care of AppArmor configuration
    * CentOS/Fedora: takes care of SELinux configuration (enable 'tor_can_network_relay' boolean)
 * OpenBSD: 
   * package installation via pkg_add (expects you to have the snapshot repository enabled in /etc/pkg.conf - until OpenBSD 5.9 is released)
    * take care of sysctl/kern.maxfiles and login.conf/openfiles-max
 * FreeBSD: 
   * the security/tor port is barely maintained 
    * [patch](https://bugs.freebsd.org/bugzilla/show_bug.cgi?id=204806) to update the port to v0.2.7.5 by Neel Chauhan
    * take care of kern.ipc.somaxconn + kern.ipc.nmbclusters
* Tor Instance Creation
 * (offline+online) key generation (on the ansible host)
 * creates multiple tor instances on a single server (default: 2 per available IP address)
 * takes care of DataDirectory creation and filesystem permissions
 * startup configuration: enable all tor instances to start at boot
   * Linux: systemd multi-instance service file (tor@.service)
    * OpenBSD: rcctl - linking the default rc script once per tor instance
    * FreeBSD: /etc/rc.local
* Tor Instance Configuration (torrc)
 * automatic MyFamily configuration
 * ContactInfo configurable
 * one logfile per instance (default)
* online key renewal (Ed25519 signing key)
