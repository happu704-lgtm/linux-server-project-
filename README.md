# linux-server-project-


harish@Nithin:~$ whoami
harish
harish@Nithin:~$ pwd
/home/harish
harish@Nithin:~$ uname -a
Linux Nithin 6.18.33.2-microsoft-standard-WSL2 #1 SMP PREEMPT_DYNAMIC Thu Jun 18 21:54:43 UTC 2026 x86_64 GNU/Linux
harish@Nithin:~$ cat /etc/os-release
PRETTY_NAME="Ubuntu 26.04 LTS"
NAME="Ubuntu"
VERSION_ID="26.04"
VERSION="26.04 (Resolute Raccoon)"
VERSION_CODENAME=resolute
ID=ubuntu
ID_LIKE=debian
HOME_URL="https://www.ubuntu.com/"
SUPPORT_URL="https://help.ubuntu.com/"
BUG_REPORT_URL="https://bugs.launchpad.net/ubuntu/"
PRIVACY_POLICY_URL="https://www.ubuntu.com/legal/terms-and-policies/privacy-policy"
UBUNTU_CODENAME=resolute
LOGO=ubuntu-logo
harish@Nithin:~$ free -h
               total        used        free      shared  buff/cache   available
Mem:           7.6Gi       610Mi       6.7Gi       3.8Mi       490Mi       7.0Gi
Swap:          2.0Gi          0B       2.0Gi
harish@Nithin:~$ sudo apt update
sudo apt upgrade -y
[sudo: authenticate] Password:
Hit:1 http://archive.ubuntu.com/ubuntu resolute InRelease
Get:2 http://security.ubuntu.com/ubuntu resolute-security InRelease [137 kB]
Get:3 http://archive.ubuntu.com/ubuntu resolute-updates InRelease [137 kB]
Get:4 http://archive.ubuntu.com/ubuntu resolute-backports InRelease [137 kB]
Get:5 http://security.ubuntu.com/ubuntu resolute-security/main amd64 Packages [856 kB]
Get:6 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 Packages [990 kB]
Get:7 http://archive.ubuntu.com/ubuntu resolute-updates/main Translation-en [220 kB]
Get:8 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 Components [110 kB]
Get:9 http://archive.ubuntu.com/ubuntu resolute-updates/universe amd64 Packages [477 kB]
Get:10 http://archive.ubuntu.com/ubuntu resolute-updates/universe Translation-en [161 kB]
Get:11 http://archive.ubuntu.com/ubuntu resolute-updates/universe amd64 Components [208 kB]
Get:12 http://archive.ubuntu.com/ubuntu resolute-updates/restricted amd64 Packages [707 kB]
Get:13 http://archive.ubuntu.com/ubuntu resolute-updates/restricted Translation-en [145 kB]
Get:14 http://archive.ubuntu.com/ubuntu resolute-updates/multiverse amd64 Packages [18.5 kB]
Get:15 http://archive.ubuntu.com/ubuntu resolute-updates/multiverse Translation-en [2512 B]
Get:16 http://archive.ubuntu.com/ubuntu resolute-backports/universe amd64 Packages [3140 B]
Get:17 http://security.ubuntu.com/ubuntu resolute-security/main Translation-en [185 kB]
Get:18 http://security.ubuntu.com/ubuntu resolute-security/main amd64 Components [46.7 kB]
Get:19 http://security.ubuntu.com/ubuntu resolute-security/universe amd64 Packages [612 kB]
Get:20 http://archive.ubuntu.com/ubuntu resolute-backports/universe amd64 Components [1056 B]
Get:21 http://security.ubuntu.com/ubuntu resolute-security/universe Translation-en [122 kB]
Get:22 http://security.ubuntu.com/ubuntu resolute-security/universe amd64 Components [62.7 kB]
Get:23 http://security.ubuntu.com/ubuntu resolute-security/restricted amd64 Packages [682 kB]
Get:24 http://security.ubuntu.com/ubuntu resolute-security/restricted Translation-en [142 kB]
Get:25 http://security.ubuntu.com/ubuntu resolute-security/multiverse amd64 Packages [28.6 kB]
Get:26 http://security.ubuntu.com/ubuntu resolute-security/multiverse Translation-en [4024 B]
Fetched 6195 kB in 4s (1657 kB/s)
243 packages can be upgraded. Run 'apt list --upgradable' to see them.
The following package was automatically installed and is no longer required:
  libllvm21
Use 'sudo apt autoremove' to remove it.

Upgrading:
  apparmor                   libctf-nobfd0           libxi6
  apport                     libctf0                 libxml2-16
  apport-core-dump-handler   libcups2t64             libxrender1
  apt                        libcurl3t64-gnutls      libxtst6
  at-spi2-common             libcurl4t64             libzstd1
  at-spi2-core               libdbus-1-3             locales
  base-files                 libdrm-amdgpu1          login
  bind9-dnsutils             libdrm-common           login.defs
  bind9-host                 libdrm-intel1           mesa-libgallium
  bind9-libs                 libdrm2                 mesa-vulkan-drivers
  binutils                   libegl-mesa0            motd-news-config
  binutils-common            libevent-core-2.1-7t64  mount
  binutils-x86-64-linux-gnu  libexpat1               nano
  bsdextrautils              libfdisk1               netplan-generator
  bsdutils                   libfreetype6            netplan.io
  bubblewrap                 libgbm1                 nginx
  byobu                      libgcc-s1               nginx-common
  ca-certificates            libgcrypt20             openssh-client
  cloud-init                 libgirepository-2.0-0   openssl
  cloud-init-base            libgl1-mesa-dri         openssl-provider-legacy
  console-setup              libglib2.0-0t64         packagekit
  console-setup-linux        libglib2.0-bin          passwd
  curl                       libglib2.0-data         patch
  dbus                       libglx-mesa0            perl
  dbus-bin                   libglycin-2-0           perl-base
  dbus-daemon                libgnutls30t64          perl-modules-5.40
  dbus-session-bus-common    libgprofng0             polkitd
  dbus-system-bus-common     libgraphite2-3          python-apt-common
  dbus-user-session          libgssapi-krb5-2        python3-apport
  dbus-x11                   libgstreamer1.0-0       python3-apt
  diffutils                  libheif-plugin-aomdec   python3-cryptography
  dirmngr                    libheif-plugin-aomenc   python3-distro-info
  distro-info                libheif1                python3-distupgrade
  distro-info-data           libibus-1.0-5           python3-httplib2
  eject                      libjxl0.11              python3-idna
  fdisk                      libk5crypto3            python3-jwt
  gawk                       libkrb5-3               python3-netplan
  gcc-16-base                libkrb5support0         python3-oauthlib
  gir1.2-girepository-3.0    liblcms2-2              python3-problem-report
  gir1.2-glib-2.0            libldap-common          python3-pyasn1
  gir1.2-packagekitglib-1.0  libldap2                python3-requests
  git                        liblzma5                python3-software-properties
  git-man                    libmount1               python3-twisted
  glycin-loaders             libnetplan1             python3-urllib3
  glycin-thumbnailers        libnghttp2-14           python3.14
  gnu-coreutils              libnss-systemd          python3.14-gdbm
  gnupg                      libpackagekit-glib2-18  python3.14-minimal
  gnupg-l10n                 libpam-modules          rsync
  gnupg-utils                libpam-modules-bin      rsyslog
  gpg                        libpam-runtime          rust-coreutils
  gpg-agent                  libpam-systemd          sed
  gpg-wks-client             libpam0g                snapd
  gpgconf                    libpciaccess0           software-properties-common
  gpgsm                      libpcre2-8-0            sudo
  gpgv                       libperl5.40             sudo-rs
  gtk-update-icon-cache      libpng16-16t64          systemd
  gzip                       libpolkit-agent-1-0     systemd-cryptsetup
  ibus-gtk3                  libpolkit-gobject-1-0   systemd-resolved
  iproute2                   libpopt0                systemd-sysv
  keyboard-configuration     libpython3.14           tar
  krb5-locales               libpython3.14-minimal   tmux
  libaom3                    libpython3.14-stdlib    tzdata
  libapparmor1               librsvg2-2              ubuntu-insights
  libapt-pkg7.0              librsvg2-common         ubuntu-minimal
  libatk-bridge2.0-0t64      libsasl2-2              ubuntu-pro-client
  libatk1.0-0t64             libsasl2-modules        ubuntu-pro-client-l10n
  libatomic1                 libsasl2-modules-db     ubuntu-release-upgrader-core
  libatspi2.0-0t64           libsframe3              ubuntu-wsl
  libattr1                   libslang2               udev
  libaudit-common            libsmartcols1           util-linux
  libaudit1                  libsqlite3-0            vim
  libavahi-client3           libssh2-1t64            vim-common
  libavahi-common-data       libssl3t64              vim-runtime
  libavahi-common3           libstdc++6              vim-tiny
  libbinutils                libsystemd-shared       wget
  libblkid1                  libsystemd0             wsl-pro-service
  libbrotli1                 libudev1                wsl-setup
  libbz2-1.0                 libuuid1                xxd
  libc-bin                   libx11-6                xz-utils
  libc-gconv-modules-extra   libx11-data             zip
  libc6                      libx11-xcb1             zlib1g

Installing dependencies:
  libllvm22  libz3-4

Summary:
  Upgrading: 243, Installing: 2, Removing: 0, Not Upgrading: 0
154 standard LTS security updates
  Download size: 231 MB
  Space needed: 143 MB / 1023 GB available

Get:1 http://security.ubuntu.com/ubuntu resolute-security/main amd64 gcc-16-base amd64 16-20260322-1ubuntu1.1 [38.4 kB]
Get:2 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 motd-news-config all 14ubuntu6.3 [5286 B]
Get:3 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libc-gconv-modules-extra amd64 2.43-2ubuntu2.8 [1363 kB]
Get:4 http://security.ubuntu.com/ubuntu resolute-security/main amd64 libgcc-s1 amd64 16-20260322-1ubuntu1.1 [80.3 kB]
Get:5 http://security.ubuntu.com/ubuntu resolute-security/main amd64 libatomic1 amd64 16-20260322-1ubuntu1.1 [11.4 kB]
Get:6 http://security.ubuntu.com/ubuntu resolute-security/main amd64 libstdc++6 amd64 16-20260322-1ubuntu1.1 [843 kB]
Get:7 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libc6 amd64 2.43-2ubuntu2.8 [2105 kB]
Get:8 http://security.ubuntu.com/ubuntu resolute-security/main amd64 tar amd64 1.35+dfsg-4ubuntu0.5 [260 kB]
Get:9 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 base-files amd64 14ubuntu6.3 [74.7 kB]
Get:10 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 diffutils amd64 1:3.12-1ubuntu0.1 [176 kB]
Get:11 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 gzip amd64 1.14-1~exp2ubuntu1.1 [106 kB]
Get:12 http://security.ubuntu.com/ubuntu resolute-security/main amd64 rsyslog amd64 8.2512.0-1ubuntu4.5 [540 kB]
Get:13 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libperl5.40 amd64 5.40.1-7ubuntu0.5 [4891 kB]
Get:14 http://security.ubuntu.com/ubuntu resolute-security/main amd64 libxi6 amd64 2:1.8.2-2ubuntu0.26.04.2 [34.4 kB]
Get:15 http://security.ubuntu.com/ubuntu resolute-security/main amd64 cloud-init-base all 26.2-0ubuntu1~26.04.3 [592 kB]
Get:16 http://security.ubuntu.com/ubuntu resolute-security/main amd64 cloud-init all 26.2-0ubuntu1~26.04.3 [2122 B]
Get:17 http://security.ubuntu.com/ubuntu resolute-security/main amd64 libheif-plugin-aomenc amd64 1.21.2-3ubuntu0.8 [20.9 kB]
Get:18 http://security.ubuntu.com/ubuntu resolute-security/main amd64 libheif1 amd64 1.21.2-3ubuntu0.8 [552 kB]
Get:19 http://security.ubuntu.com/ubuntu resolute-security/main amd64 libheif-plugin-aomdec amd64 1.21.2-3ubuntu0.8 [16.2 kB]
Get:20 http://security.ubuntu.com/ubuntu resolute-security/main amd64 libcups2t64 amd64 2.4.16-1ubuntu1.6 [271 kB]
Get:21 http://security.ubuntu.com/ubuntu resolute-security/main amd64 patch amd64 2.8-2ubuntu0.26.04.1 [95.8 kB]
Get:22 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 perl amd64 5.40.1-7ubuntu0.5 [262 kB]
Get:23 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 perl-base amd64 5.40.1-7ubuntu0.5 [1851 kB]
Get:24 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 perl-modules-5.40 all 5.40.1-7ubuntu0.5 [3213 kB]
Get:25 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libbz2-1.0 amd64 1.0.8-6ubuntu0.1 [36.2 kB]
Get:26 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 zlib1g amd64 1:1.3.dfsg+really1.3.1-1ubuntu3.2 [61.8 kB]
Get:27 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 sed amd64 4.9-2ubuntu1 [195 kB]
Get:28 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 eject amd64 2.41.3-3ubuntu2.4 [40.5 kB]
Get:29 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libfdisk1 amd64 2.41.3-3ubuntu2.4 [164 kB]
Get:30 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 bsdextrautils amd64 2.41.3-3ubuntu2.4 [86.8 kB]
Get:31 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libsmartcols1 amd64 2.41.3-3ubuntu2.4 [85.1 kB]
Get:32 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 fdisk amd64 2.41.3-3ubuntu2.4 [139 kB]
Get:33 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libblkid1 amd64 2.41.3-3ubuntu2.4 [126 kB]
Get:34 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libmount1 amd64 2.41.3-3ubuntu2.4 [160 kB]
Get:35 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 mount amd64 2.41.3-3ubuntu2.4 [136 kB]
Get:36 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libuuid1 amd64 2.41.3-3ubuntu2.4 [36.9 kB]
Get:37 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 util-linux amd64 2.41.3-3ubuntu2.4 [1070 kB]
Get:38 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libc-bin amd64 2.43-2ubuntu2.8 [701 kB]
Get:39 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 liblzma5 amd64 5.8.3-1ubuntu0.1 [146 kB]
Get:40 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 openssl-provider-legacy amd64 3.5.5-1ubuntu3.8 [39.7 kB]
Get:41 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libzstd1 amd64 1.5.7+dfsg-3ubuntu0.1 [304 kB]
Get:42 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libssl3t64 amd64 3.5.5-1ubuntu3.8 [2368 kB]
Get:43 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libsystemd0 amd64 259.9-0ubuntu0.1 [481 kB]
Get:44 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 systemd-sysv amd64 259.9-0ubuntu0.1 [9420 B]
Get:45 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 systemd-resolved amd64 259.9-0ubuntu0.1 [300 kB]
Get:46 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libpam-systemd amd64 259.9-0ubuntu0.1 [273 kB]
Get:47 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libsystemd-shared amd64 259.9-0ubuntu0.1 [2473 kB]
Get:48 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 systemd amd64 259.9-0ubuntu0.1 [3137 kB]
Get:49 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 systemd-cryptsetup amd64 259.9-0ubuntu0.1 [125 kB]
Get:50 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 udev amd64 259.9-0ubuntu0.1 [1525 kB]
Get:51 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libudev1 amd64 259.9-0ubuntu0.1 [151 kB]
Get:52 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 dbus-session-bus-common all 1.16.2-2ubuntu4.1 [49.7 kB]
Get:53 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libaudit-common all 1:4.1.2-1ubuntu0.1 [4958 B]
Get:54 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libaudit1 amd64 1:4.1.2-1ubuntu0.1 [55.1 kB]
Get:55 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libpam0g amd64 1.7.0-5ubuntu3.2 [65.0 kB]
Get:56 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libpam-runtime all 1.7.0-5ubuntu3.2 [149 kB]
Get:57 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libpam-modules-bin amd64 1.7.0-5ubuntu3.2 [45.6 kB]
Get:58 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libpam-modules amd64 1.7.0-5ubuntu3.2 [193 kB]
Get:59 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 dbus-user-session amd64 1.16.2-2ubuntu4.1 [9702 B]
Get:60 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libapparmor1 amd64 5.0.2-0ubuntu1~26.04.1 [51.3 kB]
Get:61 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libexpat1 amd64 2.7.4-1ubuntu0.5 [102 kB]
Get:62 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 dbus-x11 amd64 1.16.2-2ubuntu4.1 [23.2 kB]
Get:63 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 dbus-bin amd64 1.16.2-2ubuntu4.1 [40.0 kB]
Get:64 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 dbus-system-bus-common all 1.16.2-2ubuntu4.1 [51.1 kB]
Get:65 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 dbus amd64 1.16.2-2ubuntu4.1 [24.2 kB]
Get:66 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 dbus-daemon amd64 1.16.2-2ubuntu4.1 [119 kB]
Get:67 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libx11-6 amd64 2:1.8.13-1ubuntu0.1 [658 kB]
Get:68 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libx11-xcb1 amd64 2:1.8.13-1ubuntu0.1 [7980 B]
Get:69 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libx11-data all 2:1.8.13-1ubuntu0.1 [115 kB]
Get:70 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libdbus-1-3 amd64 1.16.2-2ubuntu4.1 [181 kB]
Get:71 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libapt-pkg7.0 amd64 3.2.2ubuntu0.1 [1141 kB]
Get:72 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libgcrypt20 amd64 1.12.0-2ubuntu1.1 [675 kB]
Get:73 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 gpgv amd64 2.4.8-4ubuntu3.2 [155 kB]
Get:74 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 apt amd64 3.2.2ubuntu0.1 [1486 kB]
Get:75 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 gnu-coreutils amd64 9.7-3ubuntu2.1 [1339 kB]
Get:76 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 login amd64 1:4.16.0-2+really2.41.3-3ubuntu2.4 [86.0 kB]
Get:77 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 console-setup-linux all 1.237ubuntu3.1 [6206 kB]
Get:78 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 console-setup all 1.237ubuntu3.1 [103 kB]
Get:79 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 keyboard-configuration all 1.237ubuntu3.1 [211 kB]
Get:80 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 python3.14 amd64 3.14.4-1ubuntu0.2 [830 kB]
Get:81 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libpython3.14 amd64 3.14.4-1ubuntu0.2 [2579 kB]
Get:82 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libpython3.14-stdlib amd64 3.14.4-1ubuntu0.2 [2415 kB]
Get:83 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 python3.14-minimal amd64 3.14.4-1ubuntu0.2 [2579 kB]
Get:84 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libpython3.14-minimal amd64 3.14.4-1ubuntu0.2 [916 kB]
Get:85 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 tzdata all 2026f-0ubuntu0.26.04.1 [193 kB]
Get:86 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libsqlite3-0 amd64 3.46.1-9ubuntu0.5 [720 kB]
Get:87 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 sudo amd64 1.9.17p2-1ubuntu3.2 [955 kB]
Get:88 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 gawk amd64 1:5.3.2-1ubuntu1.1 [527 kB]
Get:89 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libattr1 amd64 1:2.5.2-4ubuntu0.1 [12.0 kB]
Get:90 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libpcre2-8-0 amd64 10.46-1ubuntu0.1 [257 kB]
Get:91 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 login.defs all 1:4.17.4-2ubuntu3.1 [60.6 kB]
Get:92 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 passwd amd64 1:4.17.4-2ubuntu3.1 [1136 kB]
Get:93 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 rust-coreutils amd64 0.10.0-1ubuntu2~26.04.1 [4515 kB]
Get:94 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 bsdutils amd64 1:2.41.3-3ubuntu2.4 [81.0 kB]
Get:95 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 openssl amd64 3.5.5-1ubuntu3.8 [1243 kB]
Get:96 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 ca-certificates all 20261130ubuntu0.26.04.1 [131 kB]
Get:97 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 distro-info-data all 2026.10.12-0ubuntu0.26.04.1 [6382 B]
Get:98 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 distro-info amd64 1.15ubuntu0.1 [19.0 kB]
Get:99 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libglib2.0-data all 2.88.0-1ubuntu0.1 [38.5 kB]
Get:100 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libglib2.0-bin amd64 2.88.0-1ubuntu0.1 [99.4 kB]
Get:101 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 gir1.2-girepository-3.0 amd64 2.88.0-1ubuntu0.1 [25.2 kB]
Get:102 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libgirepository-2.0-0 amd64 2.88.0-1ubuntu0.1 [76.1 kB]
Get:103 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 gir1.2-glib-2.0 amd64 2.88.0-1ubuntu0.1 [183 kB]
Get:104 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libglib2.0-0t64 amd64 2.88.0-1ubuntu0.1 [1598 kB]
Get:105 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 iproute2 amd64 6.19.0-1ubuntu1.1 [1198 kB]
Get:106 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 krb5-locales all 1.22.1-2ubuntu4.3 [14.9 kB]
Get:107 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libgnutls30t64 amd64 3.8.12-2ubuntu1.1 [1029 kB]
Get:108 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libk5crypto3 amd64 1.22.1-2ubuntu4.3 [82.0 kB]
Get:109 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libgssapi-krb5-2 amd64 1.22.1-2ubuntu4.3 [147 kB]
Get:110 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libkrb5support0 amd64 1.22.1-2ubuntu4.3 [34.8 kB]
Get:111 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libkrb5-3 amd64 1.22.1-2ubuntu4.3 [361 kB]
Get:112 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 python3-netplan amd64 1.2-1ubuntu5.1 [24.8 kB]
Get:113 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 netplan-generator amd64 1.2-1ubuntu5.1 [65.1 kB]
Get:114 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 netplan.io amd64 1.2-1ubuntu5.1 [69.6 kB]
Get:115 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libnetplan1 amd64 1.2-1ubuntu5.1 [132 kB]
Get:116 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libnss-systemd amd64 259.9-0ubuntu0.1 [227 kB]
Get:117 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libpopt0 amd64 1.19+dfsg-2ubuntu0.26.04.1 [28.8 kB]
Get:118 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libslang2 amd64 2.3.3-5ubuntu0.1 [503 kB]
Get:119 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libxml2-16 amd64 2.15.2+dfsg-0.1ubuntu0.3 [607 kB]
Get:120 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 locales all 2.43-2ubuntu2.8 [4224 kB]
Get:121 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 python-apt-common all 3.1.0ubuntu1.1 [17.0 kB]
Get:122 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 gpg-wks-client amd64 2.4.8-4ubuntu3.2 [71.9 kB]
Get:123 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 dirmngr amd64 2.4.8-4ubuntu3.2 [327 kB]
Get:124 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 gnupg-utils amd64 2.4.8-4ubuntu3.2 [127 kB]
Get:125 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 gpg-agent amd64 2.4.8-4ubuntu3.2 [236 kB]
Get:126 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 gpg amd64 2.4.8-4ubuntu3.2 [637 kB]
Get:127 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 gpgconf amd64 2.4.8-4ubuntu3.2 [107 kB]
Get:128 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 gnupg all 2.4.8-4ubuntu3.2 [311 kB]
Get:129 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 gpgsm amd64 2.4.8-4ubuntu3.2 [239 kB]
Get:130 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libsasl2-modules-db amd64 2.1.28+dfsg1-9ubuntu3.1 [18.5 kB]
Get:131 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libsasl2-2 amd64 2.1.28+dfsg1-9ubuntu3.1 [54.0 kB]
Get:132 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libldap-common all 2.6.13+dfsg-0ubuntu0.26.04.1 [25.8 kB]
Get:133 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libldap2 amd64 2.6.13+dfsg-0ubuntu0.26.04.1 [194 kB]
Get:134 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 python3-apt amd64 3.1.0ubuntu1.1 [165 kB]
Get:135 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 sudo-rs amd64 0.2.13-0ubuntu1.3 [597 kB]
Get:136 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 ubuntu-pro-client-l10n amd64 38ubuntu0~26.04 [19.8 kB]
Get:137 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 ubuntu-pro-client amd64 38ubuntu0~26.04 [243 kB]
Get:138 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 vim amd64 2:9.1.2141-1ubuntu4.10 [2069 kB]
Get:139 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 vim-tiny amd64 2:9.1.2141-1ubuntu4.10 [869 kB]
Get:140 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 vim-runtime all 2:9.1.2141-1ubuntu4.10 [7516 kB]
Get:141 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 vim-common all 2:9.1.2141-1ubuntu4.10 [495 kB]
Get:142 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 ubuntu-minimal amd64 1.570.4 [8766 B]
Get:143 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 xxd amd64 2:9.1.2141-1ubuntu4.10 [69.4 kB]
Get:144 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 apparmor amd64 5.0.2-0ubuntu1~26.04.1 [380 kB]
Get:145 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libnghttp2-14 amd64 1.68.0-2ubuntu0.3 [71.2 kB]
Get:146 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 bind9-host amd64 1:9.20.24-1ubuntu0.5 [49.8 kB]
Get:147 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 bind9-dnsutils amd64 1:9.20.24-1ubuntu0.5 [164 kB]
Get:148 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 bind9-libs amd64 1:9.20.24-1ubuntu0.5 [1316 kB]
Get:149 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libdrm-common all 2.4.134-3~ubuntu0.26.04.1 [8438 B]
Get:150 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libdrm2 amd64 2.4.134-3~ubuntu0.26.04.1 [41.0 kB]
Get:151 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libpng16-16t64 amd64 1.6.57-1ubuntu0.1 [195 kB]
Get:152 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 nano amd64 8.7.1-1ubuntu0.1 [289 kB]
Get:153 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libbrotli1 amd64 1.2.0-3ubuntu0.1 [343 kB]
Get:154 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libssh2-1t64 amd64 1.11.1-1ubuntu0.26.04.4 [138 kB]
Get:155 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libcurl3t64-gnutls amd64 8.18.0-1ubuntu2.8 [421 kB]
Get:156 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 git-man all 1:2.53.0-1ubuntu1.2 [1198 kB]
Get:157 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 git amd64 1:2.53.0-1ubuntu1.2 [4235 kB]
Get:158 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 openssh-client amd64 1:10.2p1-2ubuntu3.8 [936 kB]
Get:159 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 python3-distro-info all 1.15ubuntu0.1 [6876 B]
Get:160 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 ubuntu-release-upgrader-core all 1:26.04.27 [25.0 kB]
Get:161 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 python3-distupgrade all 1:26.04.27 [107 kB]
Get:162 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 python3.14-gdbm amd64 3.14.4-1ubuntu0.2 [29.5 kB]
Get:163 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 rsync amd64 3.5.2+ds1-2ubuntu0.26.04.1 [533 kB]
Get:164 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 wget amd64 1.25.0-2ubuntu4.4 [352 kB]
Get:165 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 xz-utils amd64 5.8.3-1ubuntu0.1 [406 kB]
Get:166 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 python3-httplib2 all 0.22.0-1ubuntu0.1 [32.1 kB]
Get:167 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 python3-problem-report all 2.34.1-0ubuntu0.1 [17.4 kB]
Get:168 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 python3-apport all 2.34.1-0ubuntu0.1 [96.4 kB]
Get:169 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 apport-core-dump-handler all 2.34.1-0ubuntu0.1 [9674 B]
Get:170 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 apport all 2.34.1-0ubuntu0.1 [83.9 kB]
Get:171 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 at-spi2-common all 2.60.4-0ubuntu0.1 [6604 B]
Get:172 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libatk-bridge2.0-0t64 amd64 2.60.4-0ubuntu0.1 [67.2 kB]
Get:173 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libatk1.0-0t64 amd64 2.60.4-0ubuntu0.1 [53.5 kB]
Get:174 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 at-spi2-core amd64 2.60.4-0ubuntu0.1 [59.6 kB]
Get:175 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libatspi2.0-0t64 amd64 2.60.4-0ubuntu0.1 [85.5 kB]
Get:176 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libxtst6 amd64 2:1.2.5-1ubuntu0.1 [13.2 kB]
Get:177 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libctf-nobfd0 amd64 2.46-3ubuntu2.1 [103 kB]
Get:178 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libgprofng0 amd64 2.46-3ubuntu2.1 [898 kB]
Get:179 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libctf0 amd64 2.46-3ubuntu2.1 [100.0 kB]
Get:180 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 binutils-x86-64-linux-gnu amd64 2.46-3ubuntu2.1 [1151 kB]
Get:181 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 binutils amd64 2.46-3ubuntu2.1 [225 kB]
Get:182 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libbinutils amd64 2.46-3ubuntu2.1 [600 kB]
Get:183 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 binutils-common amd64 2.46-3ubuntu2.1 [222 kB]
Get:184 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libsframe3 amd64 2.46-3ubuntu2.1 [21.3 kB]
Get:185 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 bubblewrap amd64 0.11.1-1ubuntu0.3 [51.0 kB]
Get:186 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libevent-core-2.1-7t64 amd64 2.1.12-stable-10ubuntu0.3 [92.7 kB]
Get:187 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 tmux amd64 3.6a-2ubuntu0.3 [517 kB]
Get:188 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 byobu all 6.11-0ubuntu3.1 [103 kB]
Get:189 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 python3-idna all 3.11-1ubuntu0.1 [47.1 kB]
Get:190 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 python3-urllib3 all 2.6.3-1ubuntu1.2 [97.6 kB]
Get:191 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 python3-requests all 2.32.5+dfsg-1ubuntu1.1 [51.9 kB]
Get:192 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 python3-cryptography amd64 46.0.5-1ubuntu2.2 [1160 kB]
Get:193 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 python3-jwt all 2.10.1-4ubuntu1.5 [24.5 kB]
Get:194 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 python3-oauthlib all 3.3.1-1ubuntu0.1 [94.5 kB]
Get:195 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 curl amd64 8.18.0-1ubuntu2.8 [273 kB]
Get:196 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libcurl4t64 amd64 8.18.0-1ubuntu2.8 [430 kB]
Get:197 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libpackagekit-glib2-18 amd64 1.3.4-3ubuntu1.2 [121 kB]
Get:198 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 gir1.2-packagekitglib-1.0 amd64 1.3.4-3ubuntu1.2 [25.6 kB]
Get:199 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libaom3 amd64 3.13.1-2ubuntu0.1 [1969 kB]
Get:200 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 liblcms2-2 amd64 2.17-1ubuntu0.2 [169 kB]
Get:201 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libjxl0.11 amd64 0.11.1-6ubuntu4.3 [1269 kB]
Get:202 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 librsvg2-common amd64 2.61.3+dfsg-3ubuntu0.1 [153 kB]
Get:203 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 librsvg2-2 amd64 2.61.3+dfsg-3ubuntu0.1 [1850 kB]
Get:204 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 glycin-loaders amd64 2.1.5+ds-0ubuntu0.2 [2984 kB]
Get:205 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libglycin-2-0 amd64 2.1.5+ds-0ubuntu0.2 [1487 kB]
Get:206 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 glycin-thumbnailers amd64 2.1.5+ds-0ubuntu0.2 [223 kB]
Get:207 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 gnupg-l10n all 2.4.8-4ubuntu3.2 [69.0 kB]
Get:208 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 gtk-update-icon-cache amd64 4.22.4+ds-0ubuntu0.2 [42.7 kB]
Get:209 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libibus-1.0-5 amd64 1.5.34~rc2-1ubuntu0.1 [181 kB]
Get:210 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 ibus-gtk3 amd64 1.5.34~rc2-1ubuntu0.1 [19.7 kB]
Get:211 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libavahi-client3 amd64 0.8-18ubuntu1.1 [27.2 kB]
Get:212 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libavahi-common3 amd64 0.8-18ubuntu1.1 [23.6 kB]
Get:213 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libavahi-common-data amd64 0.8-18ubuntu1.1 [27.2 kB]
Get:214 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libdrm-amdgpu1 amd64 2.4.134-3~ubuntu0.26.04.1 [23.2 kB]
Get:215 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libpciaccess0 amd64 0.18.1-1ubuntu4.1 [19.0 kB]
Get:216 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libdrm-intel1 amd64 2.4.134-3~ubuntu0.26.04.1 [66.7 kB]
Get:217 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libgl1-mesa-dri amd64 26.2.4-1ubuntu1~26.04.1 [31.5 kB]
Get:218 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libglx-mesa0 amd64 26.2.4-1ubuntu1~26.04.1 [127 kB]
Get:219 http://archive.ubuntu.com/ubuntu resolute/universe amd64 libz3-4 amd64 4.13.3-1build1 [6887 kB]
Get:220 http://archive.ubuntu.com/ubuntu resolute/universe amd64 libllvm22 amd64 1:22.1.2-1ubuntu1 [32.1 MB]
Get:221 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libegl-mesa0 amd64 26.2.4-1ubuntu1~26.04.1 [135 kB]
Get:222 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libgbm1 amd64 26.2.4-1ubuntu1~26.04.1 [50.3 kB]
Get:223 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 mesa-libgallium amd64 26.2.4-1ubuntu1~26.04.1 [12.3 MB]
Get:224 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libfreetype6 amd64 2.14.2+dfsg-1ubuntu0.2 [409 kB]
Get:225 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libgraphite2-3 amd64 1.3.14-11ubuntu1.1 [72.9 kB]
Get:226 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libgstreamer1.0-0 amd64 1.28.2-1ubuntu0.1 [1218 kB]
Get:227 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 polkitd amd64 127-2ubuntu1.1 [102 kB]
Get:228 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libpolkit-agent-1-0 amd64 127-2ubuntu1.1 [18.1 kB]
Get:229 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libpolkit-gobject-1-0 amd64 127-2ubuntu1.1 [45.8 kB]
Get:230 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libsasl2-modules amd64 2.1.28+dfsg1-9ubuntu3.1 [68.6 kB]
Get:231 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libxrender1 amd64 1:0.9.12-1ubuntu0.26.04.1 [19.3 kB]
Get:232 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 mesa-vulkan-drivers amd64 26.2.4-1ubuntu1~26.04.1 [22.9 MB]
Get:233 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 nginx amd64 1.28.3-2ubuntu1.14 [620 kB]
Get:234 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 nginx-common all 1.28.3-2ubuntu1.14 [39.0 kB]
Get:235 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 python3-pyasn1 all 0.6.3-1ubuntu0.2 [57.6 kB]
Get:236 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 packagekit amd64 1.3.4-3ubuntu1.2 [506 kB]
Get:237 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 software-properties-common all 0.120.2 [16.6 kB]
Get:238 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 python3-software-properties all 0.120.2 [28.9 kB]
Get:239 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 python3-twisted all 25.5.0-5ubuntu0.2 [2075 kB]
Get:240 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 snapd amd64 2.78+ubuntu26.04 [25.3 MB]
Get:241 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 ubuntu-insights amd64 0.9.3ubuntu0.1 [3122 kB]
Get:242 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 wsl-setup amd64 0.6.3ubuntu~26.04.1 [10.3 kB]
Get:243 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 ubuntu-wsl amd64 1.570.4 [8694 B]
Get:244 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 wsl-pro-service amd64 0.1.19ubuntu2.1 [4629 kB]
Get:245 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 zip amd64 3.0-15ubuntu3.1 [176 kB]
Fetched 231 MB in 2min 8s (1804 kB/s)
Extracting templates from packages: 100%
Preconfiguring packages ...
(Reading database ... 36151 files and directories currently installed.)
Preparing to unpack .../motd-news-config_14ubuntu6.3_all.deb ...
Unpacking motd-news-config (14ubuntu6.3) over (14ubuntu6) ...
Preparing to unpack .../libc-gconv-modules-extra_2.43-2ubuntu2.8_amd64.deb ...
Unpacking libc-gconv-modules-extra:amd64 (2.43-2ubuntu2.8) over (2.43-2ubuntu2) ...
Setting up libc-gconv-modules-extra:amd64 (2.43-2ubuntu2.8) ...
(Reading database ... 36151 files and directories currently installed.)
Preparing to unpack .../libc6_2.43-2ubuntu2.8_amd64.deb ...
Unpacking libc6:amd64 (2.43-2ubuntu2.8) over (2.43-2ubuntu2) ...
Setting up libc6:amd64 (2.43-2ubuntu2.8) ...
(Reading database ... 36151 files and directories currently installed.)
Preparing to unpack .../gcc-16-base_16-20260322-1ubuntu1.1_amd64.deb ...
Unpacking gcc-16-base:amd64 (16-20260322-1ubuntu1.1) over (16-20260322-1ubuntu1) ...
Setting up gcc-16-base:amd64 (16-20260322-1ubuntu1.1) ...
(Reading database ... 36151 files and directories currently installed.)
Preparing to unpack .../libgcc-s1_16-20260322-1ubuntu1.1_amd64.deb ...
Unpacking libgcc-s1:amd64 (16-20260322-1ubuntu1.1) over (16-20260322-1ubuntu1) ...
Setting up libgcc-s1:amd64 (16-20260322-1ubuntu1.1) ...
(Reading database ... 36151 files and directories currently installed.)
Preparing to unpack .../libatomic1_16-20260322-1ubuntu1.1_amd64.deb ...
Unpacking libatomic1:amd64 (16-20260322-1ubuntu1.1) over (16-20260322-1ubuntu1) ...
Preparing to unpack .../libstdc++6_16-20260322-1ubuntu1.1_amd64.deb ...
Unpacking libstdc++6:amd64 (16-20260322-1ubuntu1.1) over (16-20260322-1ubuntu1) ...
Setting up libstdc++6:amd64 (16-20260322-1ubuntu1.1) ...
(Reading database ... 36151 files and directories currently installed.)
Preparing to unpack .../base-files_14ubuntu6.3_amd64.deb ...
Unpacking base-files (14ubuntu6.3) over (14ubuntu6) ...
Setting up base-files (14ubuntu6.3) ...
Installing new version of config file /etc/issue ...
Installing new version of config file /etc/issue.net ...
Installing new version of config file /etc/lsb-release ...
motd-news.service is a disabled or a static unit not running, not starting it.
(Reading database ... 36151 files and directories currently installed.)
Preparing to unpack .../diffutils_1%3a3.12-1ubuntu0.1_amd64.deb ...
Unpacking diffutils (1:3.12-1ubuntu0.1) over (1:3.12-1) ...
Setting up diffutils (1:3.12-1ubuntu0.1) ...
(Reading database ... 36151 files and directories currently installed.)
Preparing to unpack .../gzip_1.14-1~exp2ubuntu1.1_amd64.deb ...
Unpacking gzip (1.14-1~exp2ubuntu1.1) over (1.14-1~exp2ubuntu1) ...
Setting up gzip (1.14-1~exp2ubuntu1.1) ...
(Reading database ... 36151 files and directories currently installed.)
Preparing to unpack .../libperl5.40_5.40.1-7ubuntu0.5_amd64.deb ...
Unpacking libperl5.40:amd64 (5.40.1-7ubuntu0.5) over (5.40.1-7build1) ...
Preparing to unpack .../perl_5.40.1-7ubuntu0.5_amd64.deb ...
Unpacking perl (5.40.1-7ubuntu0.5) over (5.40.1-7build1) ...
Preparing to unpack .../perl-base_5.40.1-7ubuntu0.5_amd64.deb ...
Unpacking perl-base (5.40.1-7ubuntu0.5) over (5.40.1-7build1) ...
Setting up perl-base (5.40.1-7ubuntu0.5) ...
(Reading database ... 36151 files and directories currently installed.)
Preparing to unpack .../perl-modules-5.40_5.40.1-7ubuntu0.5_all.deb ...
Unpacking perl-modules-5.40 (5.40.1-7ubuntu0.5) over (5.40.1-7build1) ...
Preparing to unpack .../libbz2-1.0_1.0.8-6ubuntu0.1_amd64.deb ...
Unpacking libbz2-1.0:amd64 (1.0.8-6ubuntu0.1) over (1.0.8-6build2) ...
Setting up libbz2-1.0:amd64 (1.0.8-6ubuntu0.1) ...
(Reading database ... 36151 files and directories currently installed.)
Preparing to unpack .../zlib1g_1%3a1.3.dfsg+really1.3.1-1ubuntu3.2_amd64.deb ...
Unpacking zlib1g:amd64 (1:1.3.dfsg+really1.3.1-1ubuntu3.2) over (1:1.3.dfsg+really1.3.1-1ubuntu3) ...
Setting up zlib1g:amd64 (1:1.3.dfsg+really1.3.1-1ubuntu3.2) ...
(Reading database ... 36151 files and directories currently installed.)
Preparing to unpack .../sed_4.9-2ubuntu1_amd64.deb ...
Unpacking sed (4.9-2ubuntu1) over (4.9-2build3) ...
Setting up sed (4.9-2ubuntu1) ...
(Reading database ... 36151 files and directories currently installed.)
Preparing to unpack .../tar_1.35+dfsg-4ubuntu0.5_amd64.deb ...
Unpacking tar (1.35+dfsg-4ubuntu0.5) over (1.35+dfsg-4) ...
Setting up tar (1.35+dfsg-4ubuntu0.5) ...
(Reading database ... 36151 files and directories currently installed.)
Preparing to unpack .../eject_2.41.3-3ubuntu2.4_amd64.deb ...
Unpacking eject (2.41.3-3ubuntu2.4) over (2.41.3-3ubuntu2) ...
Preparing to unpack .../libfdisk1_2.41.3-3ubuntu2.4_amd64.deb ...
Unpacking libfdisk1:amd64 (2.41.3-3ubuntu2.4) over (2.41.3-3ubuntu2) ...
Preparing to unpack .../bsdextrautils_2.41.3-3ubuntu2.4_amd64.deb ...
Unpacking bsdextrautils (2.41.3-3ubuntu2.4) over (2.41.3-3ubuntu2) ...
Preparing to unpack .../libsmartcols1_2.41.3-3ubuntu2.4_amd64.deb ...
Unpacking libsmartcols1:amd64 (2.41.3-3ubuntu2.4) over (2.41.3-3ubuntu2) ...
Setting up libsmartcols1:amd64 (2.41.3-3ubuntu2.4) ...
(Reading database ... 36151 files and directories currently installed.)
Preparing to unpack .../fdisk_2.41.3-3ubuntu2.4_amd64.deb ...
Unpacking fdisk (2.41.3-3ubuntu2.4) over (2.41.3-3ubuntu2) ...
Preparing to unpack .../libblkid1_2.41.3-3ubuntu2.4_amd64.deb ...
Unpacking libblkid1:amd64 (2.41.3-3ubuntu2.4) over (2.41.3-3ubuntu2) ...
Setting up libblkid1:amd64 (2.41.3-3ubuntu2.4) ...
(Reading database ... 36151 files and directories currently installed.)
Preparing to unpack .../libmount1_2.41.3-3ubuntu2.4_amd64.deb ...
Unpacking libmount1:amd64 (2.41.3-3ubuntu2.4) over (2.41.3-3ubuntu2) ...
Setting up libmount1:amd64 (2.41.3-3ubuntu2.4) ...
(Reading database ... 36151 files and directories currently installed.)
Preparing to unpack .../mount_2.41.3-3ubuntu2.4_amd64.deb ...
Unpacking mount (2.41.3-3ubuntu2.4) over (2.41.3-3ubuntu2) ...
Preparing to unpack .../libuuid1_2.41.3-3ubuntu2.4_amd64.deb ...
Unpacking libuuid1:amd64 (2.41.3-3ubuntu2.4) over (2.41.3-3ubuntu2) ...
Setting up libuuid1:amd64 (2.41.3-3ubuntu2.4) ...
(Reading database ... 36151 files and directories currently installed.)
Preparing to unpack .../util-linux_2.41.3-3ubuntu2.4_amd64.deb ...
Unpacking util-linux (2.41.3-3ubuntu2.4) over (2.41.3-3ubuntu2) ...
Setting up util-linux (2.41.3-3ubuntu2.4) ...
fstrim.service is a disabled or a static unit not running, not starting it.
(Reading database ... 36151 files and directories currently installed.)
Preparing to unpack .../libc-bin_2.43-2ubuntu2.8_amd64.deb ...
Unpacking libc-bin (2.43-2ubuntu2.8) over (2.43-2ubuntu2) ...
Setting up libc-bin (2.43-2ubuntu2.8) ...
(Reading database ... 36151 files and directories currently installed.)
Preparing to unpack .../liblzma5_5.8.3-1ubuntu0.1_amd64.deb ...
Unpacking liblzma5:amd64 (5.8.3-1ubuntu0.1) over (5.8.3-1) ...
Setting up liblzma5:amd64 (5.8.3-1ubuntu0.1) ...
(Reading database ... 36151 files and directories currently installed.)
Preparing to unpack .../openssl-provider-legacy_3.5.5-1ubuntu3.8_amd64.deb ...
Unpacking openssl-provider-legacy (3.5.5-1ubuntu3.8) over (3.5.5-1ubuntu3) ...
Setting up openssl-provider-legacy (3.5.5-1ubuntu3.8) ...
(Reading database ... 36151 files and directories currently installed.)
Preparing to unpack .../libzstd1_1.5.7+dfsg-3ubuntu0.1_amd64.deb ...
Unpacking libzstd1:amd64 (1.5.7+dfsg-3ubuntu0.1) over (1.5.7+dfsg-3) ...
Setting up libzstd1:amd64 (1.5.7+dfsg-3ubuntu0.1) ...
(Reading database ... 36151 files and directories currently installed.)
Preparing to unpack .../libssl3t64_3.5.5-1ubuntu3.8_amd64.deb ...
Unpacking libssl3t64:amd64 (3.5.5-1ubuntu3.8) over (3.5.5-1ubuntu3) ...
Setting up libssl3t64:amd64 (3.5.5-1ubuntu3.8) ...
(Reading database ... 36151 files and directories currently installed.)
Preparing to unpack .../libsystemd0_259.9-0ubuntu0.1_amd64.deb ...
Unpacking libsystemd0:amd64 (259.9-0ubuntu0.1) over (259.5-0ubuntu3) ...
Setting up libsystemd0:amd64 (259.9-0ubuntu0.1) ...
(Reading database ... 36151 files and directories currently installed.)
Preparing to unpack .../systemd-sysv_259.9-0ubuntu0.1_amd64.deb ...
Unpacking systemd-sysv (259.9-0ubuntu0.1) over (259.5-0ubuntu3) ...
Preparing to unpack .../systemd-resolved_259.9-0ubuntu0.1_amd64.deb ...
Unpacking systemd-resolved (259.9-0ubuntu0.1) over (259.5-0ubuntu3) ...
Preparing to unpack .../libpam-systemd_259.9-0ubuntu0.1_amd64.deb ...
Unpacking libpam-systemd:amd64 (259.9-0ubuntu0.1) over (259.5-0ubuntu3) ...
Preparing to unpack .../libsystemd-shared_259.9-0ubuntu0.1_amd64.deb ...
Unpacking libsystemd-shared:amd64 (259.9-0ubuntu0.1) over (259.5-0ubuntu3) ...
Setting up libsystemd-shared:amd64 (259.9-0ubuntu0.1) ...
(Reading database ... 36151 files and directories currently installed.)
Preparing to unpack .../systemd_259.9-0ubuntu0.1_amd64.deb ...
Unpacking systemd (259.9-0ubuntu0.1) over (259.5-0ubuntu3) ...
Preparing to unpack .../systemd-cryptsetup_259.9-0ubuntu0.1_amd64.deb ...
Unpacking systemd-cryptsetup (259.9-0ubuntu0.1) over (259.5-0ubuntu3) ...
Preparing to unpack .../udev_259.9-0ubuntu0.1_amd64.deb ...
Unpacking udev (259.9-0ubuntu0.1) over (259.5-0ubuntu3) ...
Preparing to unpack .../libudev1_259.9-0ubuntu0.1_amd64.deb ...
Unpacking libudev1:amd64 (259.9-0ubuntu0.1) over (259.5-0ubuntu3) ...
Setting up libudev1:amd64 (259.9-0ubuntu0.1) ...
(Reading database ... 36155 files and directories currently installed.)
Preparing to unpack .../dbus-session-bus-common_1.16.2-2ubuntu4.1_all.deb ...
Unpacking dbus-session-bus-common (1.16.2-2ubuntu4.1) over (1.16.2-2ubuntu4) ...
Preparing to unpack .../libaudit-common_1%3a4.1.2-1ubuntu0.1_all.deb ...
Unpacking libaudit-common (1:4.1.2-1ubuntu0.1) over (1:4.1.2-1build1) ...
Setting up libaudit-common (1:4.1.2-1ubuntu0.1) ...
(Reading database ... 36155 files and directories currently installed.)
Preparing to unpack .../libaudit1_1%3a4.1.2-1ubuntu0.1_amd64.deb ...
Unpacking libaudit1:amd64 (1:4.1.2-1ubuntu0.1) over (1:4.1.2-1build1) ...
Setting up libaudit1:amd64 (1:4.1.2-1ubuntu0.1) ...
(Reading database ... 36155 files and directories currently installed.)
Preparing to unpack .../libpam0g_1.7.0-5ubuntu3.2_amd64.deb ...
Unpacking libpam0g:amd64 (1.7.0-5ubuntu3.2) over (1.7.0-5ubuntu3) ...
Setting up libpam0g:amd64 (1.7.0-5ubuntu3.2) ...
(Reading database ... 36155 files and directories currently installed.)
Preparing to unpack .../libpam-runtime_1.7.0-5ubuntu3.2_all.deb ...
Unpacking libpam-runtime (1.7.0-5ubuntu3.2) over (1.7.0-5ubuntu3) ...
Setting up libpam-runtime (1.7.0-5ubuntu3.2) ...
(Reading database ... 36155 files and directories currently installed.)
Preparing to unpack .../libpam-modules-bin_1.7.0-5ubuntu3.2_amd64.deb ...
Unpacking libpam-modules-bin (1.7.0-5ubuntu3.2) over (1.7.0-5ubuntu3) ...
Setting up libpam-modules-bin (1.7.0-5ubuntu3.2) ...
pam_namespace.service is a disabled or a static unit not running, not starting it.
(Reading database ... 36155 files and directories currently installed.)
Preparing to unpack .../libpam-modules_1.7.0-5ubuntu3.2_amd64.deb ...
Unpacking libpam-modules:amd64 (1.7.0-5ubuntu3.2) over (1.7.0-5ubuntu3) ...
Setting up libpam-modules:amd64 (1.7.0-5ubuntu3.2) ...
(Reading database ... 36155 files and directories currently installed.)
Preparing to unpack .../00-dbus-user-session_1.16.2-2ubuntu4.1_amd64.deb ...
Unpacking dbus-user-session (1.16.2-2ubuntu4.1) over (1.16.2-2ubuntu4) ...
Preparing to unpack .../01-libapparmor1_5.0.2-0ubuntu1~26.04.1_amd64.deb ...
Unpacking libapparmor1:amd64 (5.0.2-0ubuntu1~26.04.1) over (5.0.0~beta1-0ubuntu7) ...
Preparing to unpack .../02-libexpat1_2.7.4-1ubuntu0.5_amd64.deb ...
Unpacking libexpat1:amd64 (2.7.4-1ubuntu0.5) over (2.7.4-1) ...
Preparing to unpack .../03-dbus-x11_1.16.2-2ubuntu4.1_amd64.deb ...
Unpacking dbus-x11 (1.16.2-2ubuntu4.1) over (1.16.2-2ubuntu4) ...
Preparing to unpack .../04-dbus-bin_1.16.2-2ubuntu4.1_amd64.deb ...
Unpacking dbus-bin (1.16.2-2ubuntu4.1) over (1.16.2-2ubuntu4) ...
Preparing to unpack .../05-dbus-system-bus-common_1.16.2-2ubuntu4.1_all.deb ...
Unpacking dbus-system-bus-common (1.16.2-2ubuntu4.1) over (1.16.2-2ubuntu4) ...
Preparing to unpack .../06-dbus_1.16.2-2ubuntu4.1_amd64.deb ...
Unpacking dbus (1.16.2-2ubuntu4.1) over (1.16.2-2ubuntu4) ...
Preparing to unpack .../07-dbus-daemon_1.16.2-2ubuntu4.1_amd64.deb ...
Unpacking dbus-daemon (1.16.2-2ubuntu4.1) over (1.16.2-2ubuntu4) ...
Preparing to unpack .../08-libx11-6_2%3a1.8.13-1ubuntu0.1_amd64.deb ...
Unpacking libx11-6:amd64 (2:1.8.13-1ubuntu0.1) over (2:1.8.13-1) ...
Preparing to unpack .../09-libx11-xcb1_2%3a1.8.13-1ubuntu0.1_amd64.deb ...
Unpacking libx11-xcb1:amd64 (2:1.8.13-1ubuntu0.1) over (2:1.8.13-1) ...
Preparing to unpack .../10-libx11-data_2%3a1.8.13-1ubuntu0.1_all.deb ...
Unpacking libx11-data (2:1.8.13-1ubuntu0.1) over (2:1.8.13-1) ...
Preparing to unpack .../11-libdbus-1-3_1.16.2-2ubuntu4.1_amd64.deb ...
Unpacking libdbus-1-3:amd64 (1.16.2-2ubuntu4.1) over (1.16.2-2ubuntu4) ...
Preparing to unpack .../12-libapt-pkg7.0_3.2.2ubuntu0.1_amd64.deb ...
Unpacking libapt-pkg7.0:amd64 (3.2.2ubuntu0.1) over (3.2.0) ...
Setting up libapt-pkg7.0:amd64 (3.2.2ubuntu0.1) ...
(Reading database ... 36155 files and directories currently installed.)
Preparing to unpack .../libgcrypt20_1.12.0-2ubuntu1.1_amd64.deb ...
Unpacking libgcrypt20:amd64 (1.12.0-2ubuntu1.1) over (1.12.0-2) ...
Setting up libgcrypt20:amd64 (1.12.0-2ubuntu1.1) ...
(Reading database ... 36155 files and directories currently installed.)
Preparing to unpack .../gpgv_2.4.8-4ubuntu3.2_amd64.deb ...
Unpacking gpgv (2.4.8-4ubuntu3.2) over (2.4.8-4ubuntu3) ...
Setting up gpgv (2.4.8-4ubuntu3.2) ...
(Reading database ... 36155 files and directories currently installed.)
Preparing to unpack .../apt_3.2.2ubuntu0.1_amd64.deb ...
Unpacking apt (3.2.2ubuntu0.1) over (3.2.0) ...
Setting up apt (3.2.2ubuntu0.1) ...
(Reading database ... 36155 files and directories currently installed.)
Preparing to unpack .../gnu-coreutils_9.7-3ubuntu2.1_amd64.deb ...
Unpacking gnu-coreutils (9.7-3ubuntu2.1) over (9.7-3ubuntu2) ...
Setting up gnu-coreutils (9.7-3ubuntu2.1) ...
(Reading database ... 36155 files and directories currently installed.)
Preparing to unpack .../00-login_1%3a4.16.0-2+really2.41.3-3ubuntu2.4_amd64.deb ...
Unpacking login (1:4.16.0-2+really2.41.3-3ubuntu2.4) over (1:4.16.0-2+really2.41.3-3ubuntu2) ...
Preparing to unpack .../01-console-setup-linux_1.237ubuntu3.1_all.deb ...
Unpacking console-setup-linux (1.237ubuntu3.1) over (1.237ubuntu3) ...
Preparing to unpack .../02-console-setup_1.237ubuntu3.1_all.deb ...
Unpacking console-setup (1.237ubuntu3.1) over (1.237ubuntu3) ...
Preparing to unpack .../03-keyboard-configuration_1.237ubuntu3.1_all.deb ...
Unpacking keyboard-configuration (1.237ubuntu3.1) over (1.237ubuntu3) ...
Preparing to unpack .../04-python3.14_3.14.4-1ubuntu0.2_amd64.deb ...
Unpacking python3.14 (3.14.4-1ubuntu0.2) over (3.14.4-1) ...
Preparing to unpack .../05-libpython3.14_3.14.4-1ubuntu0.2_amd64.deb ...
Unpacking libpython3.14:amd64 (3.14.4-1ubuntu0.2) over (3.14.4-1) ...
Preparing to unpack .../06-libpython3.14-stdlib_3.14.4-1ubuntu0.2_amd64.deb ...
Unpacking libpython3.14-stdlib:amd64 (3.14.4-1ubuntu0.2) over (3.14.4-1) ...
Preparing to unpack .../07-python3.14-minimal_3.14.4-1ubuntu0.2_amd64.deb ...
Unpacking python3.14-minimal (3.14.4-1ubuntu0.2) over (3.14.4-1) ...
Preparing to unpack .../08-libpython3.14-minimal_3.14.4-1ubuntu0.2_amd64.deb ...
Unpacking libpython3.14-minimal:amd64 (3.14.4-1ubuntu0.2) over (3.14.4-1) ...
Preparing to unpack .../09-tzdata_2026f-0ubuntu0.26.04.1_all.deb ...
Unpacking tzdata (2026f-0ubuntu0.26.04.1) over (2026a-3ubuntu1) ...
Preparing to unpack .../10-libsqlite3-0_3.46.1-9ubuntu0.5_amd64.deb ...
Unpacking libsqlite3-0:amd64 (3.46.1-9ubuntu0.5) over (3.46.1-9) ...
Preparing to unpack .../11-sudo_1.9.17p2-1ubuntu3.2_amd64.deb ...
Unpacking sudo (1.9.17p2-1ubuntu3.2) over (1.9.17p2-1ubuntu3) ...
Preparing to unpack .../12-gawk_1%3a5.3.2-1ubuntu1.1_amd64.deb ...
Unpacking gawk (1:5.3.2-1ubuntu1.1) over (1:5.3.2-1ubuntu1) ...
Preparing to unpack .../13-libattr1_1%3a2.5.2-4ubuntu0.1_amd64.deb ...
Unpacking libattr1:amd64 (1:2.5.2-4ubuntu0.1) over (1:2.5.2-4) ...
Setting up libattr1:amd64 (1:2.5.2-4ubuntu0.1) ...
(Reading database ... 36155 files and directories currently installed.)
Preparing to unpack .../libpcre2-8-0_10.46-1ubuntu0.1_amd64.deb ...
Unpacking libpcre2-8-0:amd64 (10.46-1ubuntu0.1) over (10.46-1build1) ...
Setting up libpcre2-8-0:amd64 (10.46-1ubuntu0.1) ...
(Reading database ... 36155 files and directories currently installed.)
Preparing to unpack .../login.defs_1%3a4.17.4-2ubuntu3.1_all.deb ...
Unpacking login.defs (1:4.17.4-2ubuntu3.1) over (1:4.17.4-2ubuntu3) ...
Setting up login.defs (1:4.17.4-2ubuntu3.1) ...
(Reading database ... 36155 files and directories currently installed.)
Preparing to unpack .../passwd_1%3a4.17.4-2ubuntu3.1_amd64.deb ...
Unpacking passwd (1:4.17.4-2ubuntu3.1) over (1:4.17.4-2ubuntu3) ...
Setting up passwd (1:4.17.4-2ubuntu3.1) ...
(Reading database ... 36155 files and directories currently installed.)
Preparing to unpack .../rust-coreutils_0.10.0-1ubuntu2~26.04.1_amd64.deb ...
Unpacking rust-coreutils (0.10.0-1ubuntu2~26.04.1) over (0.8.0-0ubuntu3) ...
Setting up rust-coreutils (0.10.0-1ubuntu2~26.04.1) ...
(Reading database ... 36220 files and directories currently installed.)
Preparing to unpack .../000-bsdutils_1%3a2.41.3-3ubuntu2.4_amd64.deb ...
Unpacking bsdutils (1:2.41.3-3ubuntu2.4) over (1:2.41.3-3ubuntu2) ...
Preparing to unpack .../001-openssl_3.5.5-1ubuntu3.8_amd64.deb ...
Unpacking openssl (3.5.5-1ubuntu3.8) over (3.5.5-1ubuntu3) ...
Preparing to unpack .../002-ca-certificates_20261130ubuntu0.26.04.1_all.deb ...
Unpacking ca-certificates (20261130ubuntu0.26.04.1) over (20260223) ...
Preparing to unpack .../003-distro-info-data_2026.10.12-0ubuntu0.26.04.1_all.deb ...
Unpacking distro-info-data (2026.10.12-0ubuntu0.26.04.1) over (0.68build1) ...
Preparing to unpack .../004-distro-info_1.15ubuntu0.1_amd64.deb ...
Unpacking distro-info (1.15ubuntu0.1) over (1.15) ...
Preparing to unpack .../005-libglib2.0-data_2.88.0-1ubuntu0.1_all.deb ...
Unpacking libglib2.0-data (2.88.0-1ubuntu0.1) over (2.88.0-1) ...
Preparing to unpack .../006-libglib2.0-bin_2.88.0-1ubuntu0.1_amd64.deb ...
Unpacking libglib2.0-bin (2.88.0-1ubuntu0.1) over (2.88.0-1) ...
Preparing to unpack .../007-gir1.2-girepository-3.0_2.88.0-1ubuntu0.1_amd64.deb ...
Unpacking gir1.2-girepository-3.0:amd64 (2.88.0-1ubuntu0.1) over (2.88.0-1) ...
Preparing to unpack .../008-libgirepository-2.0-0_2.88.0-1ubuntu0.1_amd64.deb ...
Unpacking libgirepository-2.0-0:amd64 (2.88.0-1ubuntu0.1) over (2.88.0-1) ...
Preparing to unpack .../009-gir1.2-glib-2.0_2.88.0-1ubuntu0.1_amd64.deb ...
Unpacking gir1.2-glib-2.0:amd64 (2.88.0-1ubuntu0.1) over (2.88.0-1) ...
Preparing to unpack .../010-libglib2.0-0t64_2.88.0-1ubuntu0.1_amd64.deb ...
Unpacking libglib2.0-0t64:amd64 (2.88.0-1ubuntu0.1) over (2.88.0-1) ...
Preparing to unpack .../011-iproute2_6.19.0-1ubuntu1.1_amd64.deb ...
Unpacking iproute2 (6.19.0-1ubuntu1.1) over (6.19.0-1ubuntu1) ...
Preparing to unpack .../012-krb5-locales_1.22.1-2ubuntu4.3_all.deb ...
Unpacking krb5-locales (1.22.1-2ubuntu4.3) over (1.22.1-2ubuntu4) ...
Preparing to unpack .../013-libgnutls30t64_3.8.12-2ubuntu1.1_amd64.deb ...
Unpacking libgnutls30t64:amd64 (3.8.12-2ubuntu1.1) over (3.8.12-2ubuntu1) ...
Preparing to unpack .../014-libk5crypto3_1.22.1-2ubuntu4.3_amd64.deb ...
Unpacking libk5crypto3:amd64 (1.22.1-2ubuntu4.3) over (1.22.1-2ubuntu4) ...
Preparing to unpack .../015-libgssapi-krb5-2_1.22.1-2ubuntu4.3_amd64.deb ...
Unpacking libgssapi-krb5-2:amd64 (1.22.1-2ubuntu4.3) over (1.22.1-2ubuntu4) ...
Preparing to unpack .../016-libkrb5support0_1.22.1-2ubuntu4.3_amd64.deb ...
Unpacking libkrb5support0:amd64 (1.22.1-2ubuntu4.3) over (1.22.1-2ubuntu4) ...
Preparing to unpack .../017-libkrb5-3_1.22.1-2ubuntu4.3_amd64.deb ...
Unpacking libkrb5-3:amd64 (1.22.1-2ubuntu4.3) over (1.22.1-2ubuntu4) ...
Preparing to unpack .../018-python3-netplan_1.2-1ubuntu5.1_amd64.deb ...
Unpacking python3-netplan (1.2-1ubuntu5.1) over (1.2-1ubuntu5) ...
Preparing to unpack .../019-netplan-generator_1.2-1ubuntu5.1_amd64.deb ...
Adding 'diversion of /lib/systemd/system-generators/netplan to /lib/systemd/system-generators/netplan.usr-is-merged by netplan-generator'
Unpacking netplan-generator (1.2-1ubuntu5.1) over (1.2-1ubuntu5) ...
Preparing to unpack .../020-netplan.io_1.2-1ubuntu5.1_amd64.deb ...
Unpacking netplan.io (1.2-1ubuntu5.1) over (1.2-1ubuntu5) ...
Preparing to unpack .../021-libnetplan1_1.2-1ubuntu5.1_amd64.deb ...
Unpacking libnetplan1:amd64 (1.2-1ubuntu5.1) over (1.2-1ubuntu5) ...
Preparing to unpack .../022-libnss-systemd_259.9-0ubuntu0.1_amd64.deb ...
Unpacking libnss-systemd:amd64 (259.9-0ubuntu0.1) over (259.5-0ubuntu3) ...
Preparing to unpack .../023-libpopt0_1.19+dfsg-2ubuntu0.26.04.1_amd64.deb ...
Unpacking libpopt0:amd64 (1.19+dfsg-2ubuntu0.26.04.1) over (1.19+dfsg-2build1) ...
Preparing to unpack .../024-libslang2_2.3.3-5ubuntu0.1_amd64.deb ...
Unpacking libslang2:amd64 (2.3.3-5ubuntu0.1) over (2.3.3-5build1) ...
Preparing to unpack .../025-libxml2-16_2.15.2+dfsg-0.1ubuntu0.3_amd64.deb ...
Unpacking libxml2-16:amd64 (2.15.2+dfsg-0.1ubuntu0.3) over (2.15.2+dfsg-0.1) ...
Preparing to unpack .../026-locales_2.43-2ubuntu2.8_all.deb ...
Unpacking locales (2.43-2ubuntu2.8) over (2.43-2ubuntu2) ...
Preparing to unpack .../027-python-apt-common_3.1.0ubuntu1.1_all.deb ...
Unpacking python-apt-common (3.1.0ubuntu1.1) over (3.1.0ubuntu1) ...
Preparing to unpack .../028-gpg-wks-client_2.4.8-4ubuntu3.2_amd64.deb ...
Unpacking gpg-wks-client (2.4.8-4ubuntu3.2) over (2.4.8-4ubuntu3) ...
Preparing to unpack .../029-dirmngr_2.4.8-4ubuntu3.2_amd64.deb ...
Unpacking dirmngr (2.4.8-4ubuntu3.2) over (2.4.8-4ubuntu3) ...
Preparing to unpack .../030-gnupg-utils_2.4.8-4ubuntu3.2_amd64.deb ...
Unpacking gnupg-utils (2.4.8-4ubuntu3.2) over (2.4.8-4ubuntu3) ...
Preparing to unpack .../031-gpg-agent_2.4.8-4ubuntu3.2_amd64.deb ...
Unpacking gpg-agent (2.4.8-4ubuntu3.2) over (2.4.8-4ubuntu3) ...
Preparing to unpack .../032-gpg_2.4.8-4ubuntu3.2_amd64.deb ...
Unpacking gpg (2.4.8-4ubuntu3.2) over (2.4.8-4ubuntu3) ...
Preparing to unpack .../033-gpgconf_2.4.8-4ubuntu3.2_amd64.deb ...
Unpacking gpgconf (2.4.8-4ubuntu3.2) over (2.4.8-4ubuntu3) ...
Preparing to unpack .../034-gnupg_2.4.8-4ubuntu3.2_all.deb ...
Unpacking gnupg (2.4.8-4ubuntu3.2) over (2.4.8-4ubuntu3) ...
Preparing to unpack .../035-gpgsm_2.4.8-4ubuntu3.2_amd64.deb ...
Unpacking gpgsm (2.4.8-4ubuntu3.2) over (2.4.8-4ubuntu3) ...
Preparing to unpack .../036-libsasl2-modules-db_2.1.28+dfsg1-9ubuntu3.1_amd64.deb ...
Unpacking libsasl2-modules-db:amd64 (2.1.28+dfsg1-9ubuntu3.1) over (2.1.28+dfsg1-9ubuntu3) ...
Preparing to unpack .../037-libsasl2-2_2.1.28+dfsg1-9ubuntu3.1_amd64.deb ...
Unpacking libsasl2-2:amd64 (2.1.28+dfsg1-9ubuntu3.1) over (2.1.28+dfsg1-9ubuntu3) ...
Preparing to unpack .../038-libldap-common_2.6.13+dfsg-0ubuntu0.26.04.1_all.deb ...
Unpacking libldap-common (2.6.13+dfsg-0ubuntu0.26.04.1) over (2.6.10+dfsg-1ubuntu5) ...
Preparing to unpack .../039-libldap2_2.6.13+dfsg-0ubuntu0.26.04.1_amd64.deb ...
Unpacking libldap2:amd64 (2.6.13+dfsg-0ubuntu0.26.04.1) over (2.6.10+dfsg-1ubuntu5) ...
Preparing to unpack .../040-python3-apt_3.1.0ubuntu1.1_amd64.deb ...
Unpacking python3-apt (3.1.0ubuntu1.1) over (3.1.0ubuntu1) ...
Preparing to unpack .../041-rsyslog_8.2512.0-1ubuntu4.5_amd64.deb ...
Unpacking rsyslog (8.2512.0-1ubuntu4.5) over (8.2512.0-1ubuntu4) ...
Preparing to unpack .../042-sudo-rs_0.2.13-0ubuntu1.3_amd64.deb ...
Unpacking sudo-rs (0.2.13-0ubuntu1.3) over (0.2.13-0ubuntu1) ...
Preparing to unpack .../043-ubuntu-pro-client-l10n_38ubuntu0~26.04_amd64.deb ...
Unpacking ubuntu-pro-client-l10n (38ubuntu0~26.04) over (37.2ubuntu) ...
Preparing to unpack .../044-ubuntu-pro-client_38ubuntu0~26.04_amd64.deb ...
Unpacking ubuntu-pro-client (38ubuntu0~26.04) over (37.2ubuntu) ...
Preparing to unpack .../045-vim_2%3a9.1.2141-1ubuntu4.10_amd64.deb ...
Unpacking vim (2:9.1.2141-1ubuntu4.10) over (2:9.1.2141-1ubuntu4) ...
Preparing to unpack .../046-vim-tiny_2%3a9.1.2141-1ubuntu4.10_amd64.deb ...
Unpacking vim-tiny (2:9.1.2141-1ubuntu4.10) over (2:9.1.2141-1ubuntu4) ...
Preparing to unpack .../047-vim-runtime_2%3a9.1.2141-1ubuntu4.10_all.deb ...
Unpacking vim-runtime (2:9.1.2141-1ubuntu4.10) over (2:9.1.2141-1ubuntu4) ...
Preparing to unpack .../048-vim-common_2%3a9.1.2141-1ubuntu4.10_all.deb ...
Unpacking vim-common (2:9.1.2141-1ubuntu4.10) over (2:9.1.2141-1ubuntu4) ...
Preparing to unpack .../049-ubuntu-minimal_1.570.4_amd64.deb ...
Unpacking ubuntu-minimal (1.570.4) over (1.570) ...
Preparing to unpack .../050-xxd_2%3a9.1.2141-1ubuntu4.10_amd64.deb ...
Unpacking xxd (2:9.1.2141-1ubuntu4.10) over (2:9.1.2141-1ubuntu4) ...
Preparing to unpack .../051-apparmor_5.0.2-0ubuntu1~26.04.1_amd64.deb ...
Unpacking apparmor (5.0.2-0ubuntu1~26.04.1) over (5.0.0~beta1-0ubuntu7) ...
Preparing to unpack .../052-libnghttp2-14_1.68.0-2ubuntu0.3_amd64.deb ...
Unpacking libnghttp2-14:amd64 (1.68.0-2ubuntu0.3) over (1.68.0-2) ...
Preparing to unpack .../053-bind9-host_1%3a9.20.24-1ubuntu0.5_amd64.deb ...
Unpacking bind9-host (1:9.20.24-1ubuntu0.5) over (1:9.20.18-1ubuntu2) ...
Preparing to unpack .../054-bind9-dnsutils_1%3a9.20.24-1ubuntu0.5_amd64.deb ...
Unpacking bind9-dnsutils (1:9.20.24-1ubuntu0.5) over (1:9.20.18-1ubuntu2) ...
Preparing to unpack .../055-bind9-libs_1%3a9.20.24-1ubuntu0.5_amd64.deb ...
Unpacking bind9-libs:amd64 (1:9.20.24-1ubuntu0.5) over (1:9.20.18-1ubuntu2) ...
Preparing to unpack .../056-libdrm-common_2.4.134-3~ubuntu0.26.04.1_all.deb ...
Unpacking libdrm-common (2.4.134-3~ubuntu0.26.04.1) over (2.4.131-1) ...
Preparing to unpack .../057-libdrm2_2.4.134-3~ubuntu0.26.04.1_amd64.deb ...
Unpacking libdrm2:amd64 (2.4.134-3~ubuntu0.26.04.1) over (2.4.131-1) ...
Preparing to unpack .../058-libpng16-16t64_1.6.57-1ubuntu0.1_amd64.deb ...
Unpacking libpng16-16t64:amd64 (1.6.57-1ubuntu0.1) over (1.6.57-1) ...
Preparing to unpack .../059-nano_8.7.1-1ubuntu0.1_amd64.deb ...
Unpacking nano (8.7.1-1ubuntu0.1) over (8.7.1-1) ...
Preparing to unpack .../060-libbrotli1_1.2.0-3ubuntu0.1_amd64.deb ...
Unpacking libbrotli1:amd64 (1.2.0-3ubuntu0.1) over (1.2.0-3build1) ...
Preparing to unpack .../061-libssh2-1t64_1.11.1-1ubuntu0.26.04.4_amd64.deb ...
Unpacking libssh2-1t64:amd64 (1.11.1-1ubuntu0.26.04.4) over (1.11.1-1build2) ...
Preparing to unpack .../062-libcurl3t64-gnutls_8.18.0-1ubuntu2.8_amd64.deb ...
Unpacking libcurl3t64-gnutls:amd64 (8.18.0-1ubuntu2.8) over (8.18.0-1ubuntu2) ...
Preparing to unpack .../063-git-man_1%3a2.53.0-1ubuntu1.2_all.deb ...
Unpacking git-man (1:2.53.0-1ubuntu1.2) over (1:2.53.0-1ubuntu1) ...
Preparing to unpack .../064-git_1%3a2.53.0-1ubuntu1.2_amd64.deb ...
Unpacking git (1:2.53.0-1ubuntu1.2) over (1:2.53.0-1ubuntu1) ...
Preparing to unpack .../065-openssh-client_1%3a10.2p1-2ubuntu3.8_amd64.deb ...
Unpacking openssh-client (1:10.2p1-2ubuntu3.8) over (1:10.2p1-2ubuntu3) ...
Preparing to unpack .../066-python3-distro-info_1.15ubuntu0.1_all.deb ...
Unpacking python3-distro-info (1.15ubuntu0.1) over (1.15) ...
Preparing to unpack .../067-ubuntu-release-upgrader-core_1%3a26.04.27_all.deb ...
Unpacking ubuntu-release-upgrader-core (1:26.04.27) over (1:26.04.16) ...
Preparing to unpack .../068-python3-distupgrade_1%3a26.04.27_all.deb ...
Unpacking python3-distupgrade (1:26.04.27) over (1:26.04.16) ...
Preparing to unpack .../069-python3.14-gdbm_3.14.4-1ubuntu0.2_amd64.deb ...
Unpacking python3.14-gdbm (3.14.4-1ubuntu0.2) over (3.14.4-1) ...
Preparing to unpack .../070-rsync_3.5.2+ds1-2ubuntu0.26.04.1_amd64.deb ...
Unpacking rsync (3.5.2+ds1-2ubuntu0.26.04.1) over (3.4.1+ds1-7) ...
Preparing to unpack .../071-wget_1.25.0-2ubuntu4.4_amd64.deb ...
Unpacking wget (1.25.0-2ubuntu4.4) over (1.25.0-2ubuntu4) ...
Preparing to unpack .../072-xz-utils_5.8.3-1ubuntu0.1_amd64.deb ...
Unpacking xz-utils (5.8.3-1ubuntu0.1) over (5.8.3-1) ...
Preparing to unpack .../073-python3-httplib2_0.22.0-1ubuntu0.1_all.deb ...
Unpacking python3-httplib2 (0.22.0-1ubuntu0.1) over (0.22.0-1build1) ...
Preparing to unpack .../074-python3-problem-report_2.34.1-0ubuntu0.1_all.deb ...
Unpacking python3-problem-report (2.34.1-0ubuntu0.1) over (2.34.0-0ubuntu2) ...
Preparing to unpack .../075-python3-apport_2.34.1-0ubuntu0.1_all.deb ...
Unpacking python3-apport (2.34.1-0ubuntu0.1) over (2.34.0-0ubuntu2) ...
Preparing to unpack .../076-apport-core-dump-handler_2.34.1-0ubuntu0.1_all.deb ...
Unpacking apport-core-dump-handler (2.34.1-0ubuntu0.1) over (2.34.0-0ubuntu2) ...
Preparing to unpack .../077-apport_2.34.1-0ubuntu0.1_all.deb ...
Unpacking apport (2.34.1-0ubuntu0.1) over (2.34.0-0ubuntu2) ...
Preparing to unpack .../078-at-spi2-common_2.60.4-0ubuntu0.1_all.deb ...
Unpacking at-spi2-common (2.60.4-0ubuntu0.1) over (2.60.0-1) ...
Preparing to unpack .../079-libatk-bridge2.0-0t64_2.60.4-0ubuntu0.1_amd64.deb ...
Unpacking libatk-bridge2.0-0t64:amd64 (2.60.4-0ubuntu0.1) over (2.60.0-1) ...
Preparing to unpack .../080-libatk1.0-0t64_2.60.4-0ubuntu0.1_amd64.deb ...
Unpacking libatk1.0-0t64:amd64 (2.60.4-0ubuntu0.1) over (2.60.0-1) ...
Preparing to unpack .../081-libxi6_2%3a1.8.2-2ubuntu0.26.04.2_amd64.deb ...
Unpacking libxi6:amd64 (2:1.8.2-2ubuntu0.26.04.2) over (2:1.8.2-2) ...
Preparing to unpack .../082-at-spi2-core_2.60.4-0ubuntu0.1_amd64.deb ...
Unpacking at-spi2-core (2.60.4-0ubuntu0.1) over (2.60.0-1) ...
Preparing to unpack .../083-libatspi2.0-0t64_2.60.4-0ubuntu0.1_amd64.deb ...
Unpacking libatspi2.0-0t64:amd64 (2.60.4-0ubuntu0.1) over (2.60.0-1) ...
Preparing to unpack .../084-libxtst6_2%3a1.2.5-1ubuntu0.1_amd64.deb ...
Unpacking libxtst6:amd64 (2:1.2.5-1ubuntu0.1) over (2:1.2.5-1build1) ...
Preparing to unpack .../085-libctf-nobfd0_2.46-3ubuntu2.1_amd64.deb ...
Unpacking libctf-nobfd0:amd64 (2.46-3ubuntu2.1) over (2.46-3ubuntu2) ...
Preparing to unpack .../086-libgprofng0_2.46-3ubuntu2.1_amd64.deb ...
Unpacking libgprofng0:amd64 (2.46-3ubuntu2.1) over (2.46-3ubuntu2) ...
Preparing to unpack .../087-libctf0_2.46-3ubuntu2.1_amd64.deb ...
Unpacking libctf0:amd64 (2.46-3ubuntu2.1) over (2.46-3ubuntu2) ...
Preparing to unpack .../088-binutils-x86-64-linux-gnu_2.46-3ubuntu2.1_amd64.deb ...
Unpacking binutils-x86-64-linux-gnu (2.46-3ubuntu2.1) over (2.46-3ubuntu2) ...
Preparing to unpack .../089-binutils_2.46-3ubuntu2.1_amd64.deb ...
Unpacking binutils (2.46-3ubuntu2.1) over (2.46-3ubuntu2) ...
Preparing to unpack .../090-libbinutils_2.46-3ubuntu2.1_amd64.deb ...
Unpacking libbinutils:amd64 (2.46-3ubuntu2.1) over (2.46-3ubuntu2) ...
Preparing to unpack .../091-binutils-common_2.46-3ubuntu2.1_amd64.deb ...
Unpacking binutils-common:amd64 (2.46-3ubuntu2.1) over (2.46-3ubuntu2) ...
Preparing to unpack .../092-libsframe3_2.46-3ubuntu2.1_amd64.deb ...
Unpacking libsframe3:amd64 (2.46-3ubuntu2.1) over (2.46-3ubuntu2) ...
Preparing to unpack .../093-bubblewrap_0.11.1-1ubuntu0.3_amd64.deb ...
Unpacking bubblewrap (0.11.1-1ubuntu0.3) over (0.11.1-1) ...
Preparing to unpack .../094-libevent-core-2.1-7t64_2.1.12-stable-10ubuntu0.3_amd64.deb ...
Unpacking libevent-core-2.1-7t64:amd64 (2.1.12-stable-10ubuntu0.3) over (2.1.12-stable-10build2) ...
Preparing to unpack .../095-tmux_3.6a-2ubuntu0.3_amd64.deb ...
Unpacking tmux (3.6a-2ubuntu0.3) over (3.6a-2) ...
Preparing to unpack .../096-byobu_6.11-0ubuntu3.1_all.deb ...
Unpacking byobu (6.11-0ubuntu3.1) over (6.11-0ubuntu3) ...
Preparing to unpack .../097-cloud-init-base_26.2-0ubuntu1~26.04.3_all.deb ...
Unpacking cloud-init-base (26.2-0ubuntu1~26.04.3) over (26.1-0ubuntu2) ...
Preparing to unpack .../098-cloud-init_26.2-0ubuntu1~26.04.3_all.deb ...
Unpacking cloud-init (26.2-0ubuntu1~26.04.3) over (26.1-0ubuntu2) ...
Preparing to unpack .../099-python3-idna_3.11-1ubuntu0.1_all.deb ...
Unpacking python3-idna (3.11-1ubuntu0.1) over (3.11-1) ...
Preparing to unpack .../100-python3-urllib3_2.6.3-1ubuntu1.2_all.deb ...
Unpacking python3-urllib3 (2.6.3-1ubuntu1.2) over (2.6.3-1ubuntu1) ...
Preparing to unpack .../101-python3-requests_2.32.5+dfsg-1ubuntu1.1_all.deb ...
Unpacking python3-requests (2.32.5+dfsg-1ubuntu1.1) over (2.32.5+dfsg-1ubuntu1) ...
Preparing to unpack .../102-python3-cryptography_46.0.5-1ubuntu2.2_amd64.deb ...
Unpacking python3-cryptography (46.0.5-1ubuntu2.2) over (46.0.5-1ubuntu2) ...
Preparing to unpack .../103-python3-jwt_2.10.1-4ubuntu1.5_all.deb ...
Unpacking python3-jwt (2.10.1-4ubuntu1.5) over (2.10.1-4ubuntu1) ...
Preparing to unpack .../104-python3-oauthlib_3.3.1-1ubuntu0.1_all.deb ...
Unpacking python3-oauthlib (3.3.1-1ubuntu0.1) over (3.3.1-1build1) ...
Preparing to unpack .../105-curl_8.18.0-1ubuntu2.8_amd64.deb ...
Unpacking curl (8.18.0-1ubuntu2.8) over (8.18.0-1ubuntu2) ...
Preparing to unpack .../106-libcurl4t64_8.18.0-1ubuntu2.8_amd64.deb ...
Unpacking libcurl4t64:amd64 (8.18.0-1ubuntu2.8) over (8.18.0-1ubuntu2) ...
Preparing to unpack .../107-libpackagekit-glib2-18_1.3.4-3ubuntu1.2_amd64.deb ...
Unpacking libpackagekit-glib2-18:amd64 (1.3.4-3ubuntu1.2) over (1.3.4-3) ...
Preparing to unpack .../108-gir1.2-packagekitglib-1.0_1.3.4-3ubuntu1.2_amd64.deb ...
Unpacking gir1.2-packagekitglib-1.0 (1.3.4-3ubuntu1.2) over (1.3.4-3) ...
Preparing to unpack .../109-libaom3_3.13.1-2ubuntu0.1_amd64.deb ...
Unpacking libaom3:amd64 (3.13.1-2ubuntu0.1) over (3.13.1-2) ...
Preparing to unpack .../110-libheif-plugin-aomenc_1.21.2-3ubuntu0.8_amd64.deb ...
Unpacking libheif-plugin-aomenc:amd64 (1.21.2-3ubuntu0.8) over (1.21.2-3) ...
Preparing to unpack .../111-libheif1_1.21.2-3ubuntu0.8_amd64.deb ...
Unpacking libheif1:amd64 (1.21.2-3ubuntu0.8) over (1.21.2-3) ...
Preparing to unpack .../112-libheif-plugin-aomdec_1.21.2-3ubuntu0.8_amd64.deb ...
Unpacking libheif-plugin-aomdec:amd64 (1.21.2-3ubuntu0.8) over (1.21.2-3) ...
Preparing to unpack .../113-liblcms2-2_2.17-1ubuntu0.2_amd64.deb ...
Unpacking liblcms2-2:amd64 (2.17-1ubuntu0.2) over (2.17-1) ...
Preparing to unpack .../114-libjxl0.11_0.11.1-6ubuntu4.3_amd64.deb ...
Unpacking libjxl0.11:amd64 (0.11.1-6ubuntu4.3) over (0.11.1-6ubuntu4) ...
Preparing to unpack .../115-librsvg2-common_2.61.3+dfsg-3ubuntu0.1_amd64.deb ...
Unpacking librsvg2-common:amd64 (2.61.3+dfsg-3ubuntu0.1) over (2.61.3+dfsg-3) ...
Preparing to unpack .../116-librsvg2-2_2.61.3+dfsg-3ubuntu0.1_amd64.deb ...
Unpacking librsvg2-2:amd64 (2.61.3+dfsg-3ubuntu0.1) over (2.61.3+dfsg-3) ...
Preparing to unpack .../117-glycin-loaders_2.1.5+ds-0ubuntu0.2_amd64.deb ...
Unpacking glycin-loaders (2.1.5+ds-0ubuntu0.2) over (2.1.1+ds-0ubuntu1) ...
Preparing to unpack .../118-libglycin-2-0_2.1.5+ds-0ubuntu0.2_amd64.deb ...
Unpacking libglycin-2-0:amd64 (2.1.5+ds-0ubuntu0.2) over (2.1.1+ds-0ubuntu1) ...
Preparing to unpack .../119-glycin-thumbnailers_2.1.5+ds-0ubuntu0.2_amd64.deb ...
Unpacking glycin-thumbnailers (2.1.5+ds-0ubuntu0.2) over (2.1.1+ds-0ubuntu1) ...
Preparing to unpack .../120-gnupg-l10n_2.4.8-4ubuntu3.2_all.deb ...
Unpacking gnupg-l10n (2.4.8-4ubuntu3.2) over (2.4.8-4ubuntu3) ...
Preparing to unpack .../121-gtk-update-icon-cache_4.22.4+ds-0ubuntu0.2_amd64.deb ...
Unpacking gtk-update-icon-cache (4.22.4+ds-0ubuntu0.2) over (4.22.2+ds-1ubuntu1) ...
Preparing to unpack .../122-libibus-1.0-5_1.5.34~rc2-1ubuntu0.1_amd64.deb ...
Unpacking libibus-1.0-5:amd64 (1.5.34~rc2-1ubuntu0.1) over (1.5.34~rc2-1) ...
Preparing to unpack .../123-ibus-gtk3_1.5.34~rc2-1ubuntu0.1_amd64.deb ...
Unpacking ibus-gtk3:amd64 (1.5.34~rc2-1ubuntu0.1) over (1.5.34~rc2-1) ...
Preparing to unpack .../124-libavahi-client3_0.8-18ubuntu1.1_amd64.deb ...
Unpacking libavahi-client3:amd64 (0.8-18ubuntu1.1) over (0.8-18ubuntu1) ...
Preparing to unpack .../125-libavahi-common3_0.8-18ubuntu1.1_amd64.deb ...
Unpacking libavahi-common3:amd64 (0.8-18ubuntu1.1) over (0.8-18ubuntu1) ...
Preparing to unpack .../126-libavahi-common-data_0.8-18ubuntu1.1_amd64.deb ...
Unpacking libavahi-common-data:amd64 (0.8-18ubuntu1.1) over (0.8-18ubuntu1) ...
Preparing to unpack .../127-libcups2t64_2.4.16-1ubuntu1.6_amd64.deb ...
Unpacking libcups2t64:amd64 (2.4.16-1ubuntu1.6) over (2.4.16-1ubuntu1) ...
Preparing to unpack .../128-libdrm-amdgpu1_2.4.134-3~ubuntu0.26.04.1_amd64.deb ...
Unpacking libdrm-amdgpu1:amd64 (2.4.134-3~ubuntu0.26.04.1) over (2.4.131-1) ...
Preparing to unpack .../129-libpciaccess0_0.18.1-1ubuntu4.1_amd64.deb ...
Unpacking libpciaccess0:amd64 (0.18.1-1ubuntu4.1) over (0.18.1-1ubuntu4) ...
Preparing to unpack .../130-libdrm-intel1_2.4.134-3~ubuntu0.26.04.1_amd64.deb ...
Unpacking libdrm-intel1:amd64 (2.4.134-3~ubuntu0.26.04.1) over (2.4.131-1) ...
Preparing to unpack .../131-libgl1-mesa-dri_26.2.4-1ubuntu1~26.04.1_amd64.deb ...
Unpacking libgl1-mesa-dri:amd64 (26.2.4-1ubuntu1~26.04.1) over (26.0.3-1ubuntu1) ...
Preparing to unpack .../132-libglx-mesa0_26.2.4-1ubuntu1~26.04.1_amd64.deb ...
Unpacking libglx-mesa0:amd64 (26.2.4-1ubuntu1~26.04.1) over (26.0.3-1ubuntu1) ...
Selecting previously unselected package libz3-4:amd64.
Preparing to unpack .../133-libz3-4_4.13.3-1build1_amd64.deb ...
Unpacking libz3-4:amd64 (4.13.3-1build1) ...
Selecting previously unselected package libllvm22:amd64.
Preparing to unpack .../134-libllvm22_1%3a22.1.2-1ubuntu1_amd64.deb ...
Unpacking libllvm22:amd64 (1:22.1.2-1ubuntu1) ...
Preparing to unpack .../135-libegl-mesa0_26.2.4-1ubuntu1~26.04.1_amd64.deb ...
Unpacking libegl-mesa0:amd64 (26.2.4-1ubuntu1~26.04.1) over (26.0.3-1ubuntu1) ...
Preparing to unpack .../136-libgbm1_26.2.4-1ubuntu1~26.04.1_amd64.deb ...
Unpacking libgbm1:amd64 (26.2.4-1ubuntu1~26.04.1) over (26.0.3-1ubuntu1) ...
Preparing to unpack .../137-mesa-libgallium_26.2.4-1ubuntu1~26.04.1_amd64.deb ...
Unpacking mesa-libgallium:amd64 (26.2.4-1ubuntu1~26.04.1) over (26.0.3-1ubuntu1) ...
Preparing to unpack .../138-libfreetype6_2.14.2+dfsg-1ubuntu0.2_amd64.deb ...
Unpacking libfreetype6:amd64 (2.14.2+dfsg-1ubuntu0.2) over (2.14.2+dfsg-1) ...
Preparing to unpack .../139-libgraphite2-3_1.3.14-11ubuntu1.1_amd64.deb ...
Unpacking libgraphite2-3:amd64 (1.3.14-11ubuntu1.1) over (1.3.14-11ubuntu1) ...
Preparing to unpack .../140-libgstreamer1.0-0_1.28.2-1ubuntu0.1_amd64.deb ...
Unpacking libgstreamer1.0-0:amd64 (1.28.2-1ubuntu0.1) over (1.28.2-1) ...
Preparing to unpack .../141-polkitd_127-2ubuntu1.1_amd64.deb ...
Unpacking polkitd (127-2ubuntu1.1) over (127-2ubuntu1) ...
Preparing to unpack .../142-libpolkit-agent-1-0_127-2ubuntu1.1_amd64.deb ...
Unpacking libpolkit-agent-1-0:amd64 (127-2ubuntu1.1) over (127-2ubuntu1) ...
Preparing to unpack .../143-libpolkit-gobject-1-0_127-2ubuntu1.1_amd64.deb ...
Unpacking libpolkit-gobject-1-0:amd64 (127-2ubuntu1.1) over (127-2ubuntu1) ...
Preparing to unpack .../144-libsasl2-modules_2.1.28+dfsg1-9ubuntu3.1_amd64.deb ...
Unpacking libsasl2-modules:amd64 (2.1.28+dfsg1-9ubuntu3.1) over (2.1.28+dfsg1-9ubuntu3) ...
Preparing to unpack .../145-libxrender1_1%3a0.9.12-1ubuntu0.26.04.1_amd64.deb ...
Unpacking libxrender1:amd64 (1:0.9.12-1ubuntu0.26.04.1) over (1:0.9.12-1build1) ...
Preparing to unpack .../146-mesa-vulkan-drivers_26.2.4-1ubuntu1~26.04.1_amd64.deb ...
Unpacking mesa-vulkan-drivers:amd64 (26.2.4-1ubuntu1~26.04.1) over (26.0.3-1ubuntu1) ...
Preparing to unpack .../147-nginx_1.28.3-2ubuntu1.14_amd64.deb ...
Unpacking nginx (1.28.3-2ubuntu1.14) over (1.28.3-2ubuntu1.11) ...
Preparing to unpack .../148-nginx-common_1.28.3-2ubuntu1.14_all.deb ...
Unpacking nginx-common (1.28.3-2ubuntu1.14) over (1.28.3-2ubuntu1.11) ...
Preparing to unpack .../149-patch_2.8-2ubuntu0.26.04.1_amd64.deb ...
Unpacking patch (2.8-2ubuntu0.26.04.1) over (2.8-2build1) ...
Preparing to unpack .../150-python3-pyasn1_0.6.3-1ubuntu0.2_all.deb ...
Unpacking python3-pyasn1 (0.6.3-1ubuntu0.2) over (0.6.3-1) ...
Preparing to unpack .../151-packagekit_1.3.4-3ubuntu1.2_amd64.deb ...
Unpacking packagekit (1.3.4-3ubuntu1.2) over (1.3.4-3) ...
Preparing to unpack .../152-software-properties-common_0.120.2_all.deb ...
Unpacking software-properties-common (0.120.2) over (0.120) ...
Preparing to unpack .../153-python3-software-properties_0.120.2_all.deb ...
Unpacking python3-software-properties (0.120.2) over (0.120) ...
Preparing to unpack .../154-python3-twisted_25.5.0-5ubuntu0.2_all.deb ...
Unpacking python3-twisted (25.5.0-5ubuntu0.2) over (25.5.0-5) ...
Preparing to unpack .../155-snapd_2.78+ubuntu26.04_amd64.deb ...
Unpacking snapd (2.78+ubuntu26.04) over (2.74.1+ubuntu26.04.4) ...
dpkg: warning: unable to delete old directory '/lib/udev': Directory not empty
Preparing to unpack .../156-ubuntu-insights_0.9.3ubuntu0.1_amd64.deb ...
Unpacking ubuntu-insights (0.9.3ubuntu0.1) over (0.9.3ubuntu) ...
Preparing to unpack .../157-wsl-setup_0.6.3ubuntu~26.04.1_amd64.deb ...
Unpacking wsl-setup (0.6.3ubuntu~26.04.1) over (0.6.2ubuntu) ...
Preparing to unpack .../158-ubuntu-wsl_1.570.4_amd64.deb ...
Unpacking ubuntu-wsl (1.570.4) over (1.570) ...
Preparing to unpack .../159-wsl-pro-service_0.1.19ubuntu2.1_amd64.deb ...
Unpacking wsl-pro-service (0.1.19ubuntu2.1) over (0.1.19ubuntu2) ...
Preparing to unpack .../160-zip_3.0-15ubuntu3.1_amd64.deb ...
Unpacking zip (3.0-15ubuntu3.1) over (3.0-15ubuntu3) ...
Setting up libgnutls30t64:amd64 (3.8.12-2ubuntu1.1) ...
Setting up libexpat1:amd64 (2.7.4-1ubuntu0.5) ...
Setting up bubblewrap (0.11.1-1ubuntu0.3) ...
Setting up motd-news-config (14ubuntu6.3) ...
Setting up libgraphite2-3:amd64 (1.3.14-11ubuntu1.1) ...
Setting up liblcms2-2:amd64 (2.17-1ubuntu0.2) ...
Setting up libaom3:amd64 (3.13.1-2ubuntu0.1) ...
Setting up libpciaccess0:amd64 (0.18.1-1ubuntu4.1) ...
Setting up libapparmor1:amd64 (5.0.2-0ubuntu1~26.04.1) ...
Setting up bsdextrautils (2.41.3-3ubuntu2.4) ...
Setting up wget (1.25.0-2ubuntu4.4) ...
Setting up bsdutils (1:2.41.3-3ubuntu2.4) ...
Setting up python3-jwt (2.10.1-4ubuntu1.5) ...
Setting up gawk (1:5.3.2-1ubuntu1.1) ...
Setting up python3-problem-report (2.34.1-0ubuntu0.1) ...
Setting up distro-info-data (2026.10.12-0ubuntu0.26.04.1) ...
Setting up iproute2 (6.19.0-1ubuntu1.1) ...
Setting up libxml2-16:amd64 (2.15.2+dfsg-0.1ubuntu0.3) ...
Setting up libbrotli1:amd64 (1.2.0-3ubuntu0.1) ...
Setting up libpython3.14-minimal:amd64 (3.14.4-1ubuntu0.2) ...
Setting up libsqlite3-0:amd64 (3.46.1-9ubuntu0.5) ...
Setting up libsasl2-modules:amd64 (2.1.28+dfsg1-9ubuntu3.1) ...
Setting up rsyslog (8.2512.0-1ubuntu4.5) ...
warn: The user `syslog' is already a member of `adm'.
Setting up binutils-common:amd64 (2.46-3ubuntu2.1) ...
Setting up libnghttp2-14:amd64 (1.68.0-2ubuntu0.3) ...
Setting up libsframe3:amd64 (2.46-3ubuntu2.1) ...
Setting up libctf-nobfd0:amd64 (2.46-3ubuntu2.1) ...
Setting up nginx-common (1.28.3-2ubuntu1.14) ...
Setting up libnss-systemd:amd64 (259.9-0ubuntu0.1) ...
Setting up krb5-locales (1.22.1-2ubuntu4.3) ...
Setting up ubuntu-insights (0.9.3ubuntu0.1) ...
Setting up locales (2.43-2ubuntu2.8) ...
Generating locales (this might take a while)...
Generation complete.
Setting up libldap-common (2.6.13+dfsg-0ubuntu0.26.04.1) ...
Setting up xxd (2:9.1.2141-1ubuntu4.10) ...
Setting up libkrb5support0:amd64 (1.22.1-2ubuntu4.3) ...
Setting up libsasl2-modules-db:amd64 (2.1.28+dfsg1-9ubuntu3.1) ...
Setting up tzdata (2026f-0ubuntu0.26.04.1) ...

Current default time zone: 'Etc/UTC'
Local time is now:      Sun Dec 13 13:25:19 UTC 2026.
Universal Time is now:  Sun Dec 13 13:25:19 UTC 2026.
Run 'dpkg-reconfigure tzdata' if you wish to change it.

Setting up eject (2.41.3-3ubuntu2.4) ...
Setting up apparmor (5.0.2-0ubuntu1~26.04.1) ...
Installing new version of config file /etc/apparmor.d/Xorg ...
Installing new version of config file /etc/apparmor.d/abstractions/audio ...
Installing new version of config file /etc/apparmor.d/abstractions/authentication ...
Installing new version of config file /etc/apparmor.d/abstractions/base ...
Installing new version of config file /etc/apparmor.d/abstractions/dovecot-common ...
Installing new version of config file /etc/apparmor.d/abstractions/fonts ...
Installing new version of config file /etc/apparmor.d/abstractions/nameservice ...
Installing new version of config file /etc/apparmor.d/abstractions/nameservice-strict ...
Installing new version of config file /etc/apparmor.d/abstractions/postfix-common ...
Installing new version of config file /etc/apparmor.d/abstractions/transmission-common ...
Installing new version of config file /etc/apparmor.d/abstractions/wutmp ...
Installing new version of config file /etc/apparmor.d/alsamixer ...
Installing new version of config file /etc/apparmor.d/brave ...
Installing new version of config file /etc/apparmor.d/dig ...
Installing new version of config file /etc/apparmor.d/fusermount3 ...
Installing new version of config file /etc/apparmor.d/irssi ...
Installing new version of config file /etc/apparmor.d/linux-boot-prober ...
Installing new version of config file /etc/apparmor.d/lsblk ...
Installing new version of config file /etc/apparmor.d/lsusb ...
Installing new version of config file /etc/apparmor.d/os-prober ...
Installing new version of config file /etc/apparmor.d/plasmashell ...
Installing new version of config file /etc/apparmor.d/proftpd ...
Installing new version of config file /etc/apparmor.d/systemd-detect-virt ...
Installing new version of config file /etc/apparmor.d/tnftp ...
Installing new version of config file /etc/apparmor.d/transmission ...
Installing new version of config file /etc/apparmor.d/tunables/coreutils ...
Installing new version of config file /etc/apparmor.d/who ...
Setting up zip (3.0-15ubuntu3.1) ...
Setting up libz3-4:amd64 (4.13.3-1build1) ...
Setting up libglib2.0-data (2.88.0-1ubuntu0.1) ...
Setting up vim-common (2:9.1.2141-1ubuntu4.10) ...
Setting up libslang2:amd64 (2.3.3-5ubuntu0.1) ...
Setting up python3.14-gdbm (3.14.4-1ubuntu0.2) ...
Setting up systemd-cryptsetup (259.9-0ubuntu0.1) ...
Setting up libx11-data (2:1.8.13-1ubuntu0.1) ...
Setting up gnupg-l10n (2.4.8-4ubuntu3.2) ...
Setting up python3-cryptography (46.0.5-1ubuntu2.2) ...
Setting up libavahi-common-data:amd64 (0.8-18ubuntu1.1) ...
Setting up libdbus-1-3:amd64 (1.16.2-2ubuntu4.1) ...
Setting up xz-utils (5.8.3-1ubuntu0.1) ...
Setting up libpng16-16t64:amd64 (1.6.57-1ubuntu0.1) ...
Setting up libatomic1:amd64 (16-20260322-1ubuntu1.1) ...
Setting up python3-idna (3.11-1ubuntu0.1) ...
Setting up patch (2.8-2ubuntu0.26.04.1) ...
Setting up sudo (1.9.17p2-1ubuntu3.2) ...
update-alternatives: warning: forcing reinstallation of alternative /usr/lib/cargo/bin/sudo because link group sudo is broken
Setting up libk5crypto3:amd64 (1.22.1-2ubuntu4.3) ...
Setting up libsasl2-2:amd64 (2.1.28+dfsg1-9ubuntu3.1) ...
Setting up python3-urllib3 (2.6.3-1ubuntu1.2) ...
Setting up libfdisk1:amd64 (2.41.3-3ubuntu2.4) ...
Setting up nano (8.7.1-1ubuntu0.1) ...
Setting up python-apt-common (3.1.0ubuntu1.1) ...
Setting up mount (2.41.3-3ubuntu2.4) ...
Setting up perl-modules-5.40 (5.40.1-7ubuntu0.5) ...
Setting up at-spi2-common (2.60.4-0ubuntu0.1) ...
Setting up libllvm22:amd64 (1:22.1.2-1ubuntu1) ...
Setting up dbus-session-bus-common (1.16.2-2ubuntu4.1) ...
Setting up gpgconf (2.4.8-4ubuntu3.2) ...
Setting up python3-pyasn1 (0.6.3-1ubuntu0.2) ...
Setting up git-man (1:2.53.0-1ubuntu1.2) ...
Setting up libx11-6:amd64 (2:1.8.13-1ubuntu0.1) ...
Setting up libkrb5-3:amd64 (1.22.1-2ubuntu4.3) ...
Setting up libevent-core-2.1-7t64:amd64 (2.1.12-stable-10ubuntu0.3) ...
Setting up libssh2-1t64:amd64 (1.11.1-1ubuntu0.26.04.4) ...
Setting up keyboard-configuration (1.237ubuntu3.1) ...
Your console font configuration will be updated the next time your system
boots. If you want to update it now, run 'setupcon' from a virtual console.
Setting up libbinutils:amd64 (2.46-3ubuntu2.1) ...
Setting up vim-runtime (2:9.1.2141-1ubuntu4.10) ...
Setting up dbus-system-bus-common (1.16.2-2ubuntu4.1) ...
Setting up openssl (3.5.5-1ubuntu3.8) ...
Setting up libdrm-common (2.4.134-3~ubuntu0.26.04.1) ...
Setting up python3-distro-info (1.15ubuntu0.1) ...
Setting up libjxl0.11:amd64 (0.11.1-6ubuntu4.3) ...
Setting up tmux (3.6a-2ubuntu0.3) ...
Setting up python3.14-minimal (3.14.4-1ubuntu0.2) ...
Setting up libldap2:amd64 (2.6.13+dfsg-0ubuntu0.26.04.1) ...
Setting up dbus-bin (1.16.2-2ubuntu4.1) ...
Setting up gpg (2.4.8-4ubuntu3.2) ...
Setting up sudo-rs (0.2.13-0ubuntu1.3) ...
Setting up libpopt0:amd64 (1.19+dfsg-2ubuntu0.26.04.1) ...
Setting up gnupg-utils (2.4.8-4ubuntu3.2) ...
Setting up login (1:4.16.0-2+really2.41.3-3ubuntu2.4) ...
Setting up libctf0:amd64 (2.46-3ubuntu2.1) ...
Setting up distro-info (1.15ubuntu0.1) ...
Setting up byobu (6.11-0ubuntu3.1) ...
Setting up libx11-xcb1:amd64 (2:1.8.13-1ubuntu0.1) ...
Setting up gpg-agent (2.4.8-4ubuntu3.2) ...
Setting up libxi6:amd64 (2:1.8.2-2ubuntu0.26.04.2) ...
Setting up libxrender1:amd64 (1:0.9.12-1ubuntu0.26.04.1) ...
Setting up nginx (1.28.3-2ubuntu1.14) ...
 * Upgrading binary nginx                                                        [ OK ]
Setting up libpython3.14-stdlib:amd64 (3.14.4-1ubuntu0.2) ...
Setting up python3-apt (3.1.0ubuntu1.1) ...
Setting up libxtst6:amd64 (2:1.2.5-1ubuntu0.1) ...
Setting up gpgsm (2.4.8-4ubuntu3.2) ...
Setting up libavahi-common3:amd64 (0.8-18ubuntu1.1) ...
Setting up systemd (259.9-0ubuntu0.1) ...
Setting up dbus-daemon (1.16.2-2ubuntu4.1) ...
Setting up vim-tiny (2:9.1.2141-1ubuntu4.10) ...
Setting up python3-distupgrade (1:26.04.27) ...
Setting up fdisk (2.41.3-3ubuntu2.4) ...
Setting up libperl5.40:amd64 (5.40.1-7ubuntu0.5) ...
Setting up dirmngr (2.4.8-4ubuntu3.2) ...
Setting up ca-certificates (20261130ubuntu0.26.04.1) ...
Updating certificates in /etc/ssl/certs...
rehash: warning: skipping ca-certificates.crt, it does not contain exactly one certificate or CRL
6 added, 38 removed; done.
Running hooks in /etc/ca-certificates/update.d...
done.
Setting up perl (5.40.1-7ubuntu0.5) ...
Setting up libglib2.0-0t64:amd64 (2.88.0-1ubuntu0.1) ...
Setting up libgprofng0:amd64 (2.46-3ubuntu2.1) ...
Setting up python3-oauthlib (3.3.1-1ubuntu0.1) ...
Setting up libfreetype6:amd64 (2.14.2+dfsg-1ubuntu0.2) ...
Setting up python3-software-properties (0.120.2) ...
Setting up python3-twisted (25.5.0-5ubuntu0.2) ...
/usr/lib/python3/dist-packages/twisted/internet/test/test_posixbase.py:55: SyntaxWarning: 'return' in a 'finally' block
  return
Setting up libatspi2.0-0t64:amd64 (2.60.4-0ubuntu0.1) ...
Setting up dbus (1.16.2-2ubuntu4.1) ...
A reboot is required to replace the running dbus-daemon.
Please reboot the system when convenient.
Setting up python3-requests (2.32.5+dfsg-1ubuntu1.1) ...
Setting up libgssapi-krb5-2:amd64 (1.22.1-2ubuntu4.3) ...
Setting up udev (259.9-0ubuntu0.1) ...
Setting up ubuntu-release-upgrader-core (1:26.04.27) ...
Installing new version of config file /etc/update-manager/release-upgrades ...
Setting up gir1.2-glib-2.0:amd64 (2.88.0-1ubuntu0.1) ...
Setting up libdrm2:amd64 (2.4.134-3~ubuntu0.26.04.1) ...
Setting up at-spi2-core (2.60.4-0ubuntu0.1) ...
Setting up dbus-x11 (1.16.2-2ubuntu4.1) ...
Setting up gnupg (2.4.8-4ubuntu3.2) ...
Setting up python3-httplib2 (0.22.0-1ubuntu0.1) ...
Setting up libpython3.14:amd64 (3.14.4-1ubuntu0.2) ...
Setting up console-setup-linux (1.237ubuntu3.1) ...
Setting up python3.14 (3.14.4-1ubuntu0.2) ...
Setting up ubuntu-pro-client (38ubuntu0~26.04) ...
Installing new version of config file /etc/apparmor.d/ubuntu_pro_esm_cache ...
Setting up libavahi-client3:amd64 (0.8-18ubuntu1.1) ...
Setting up libpolkit-gobject-1-0:amd64 (127-2ubuntu1.1) ...
Setting up libgstreamer1.0-0:amd64 (1.28.2-1ubuntu0.1) ...
Setcap worked! gst-ptp-helper is not suid!
Setting up rsync (3.5.2+ds1-2ubuntu0.26.04.1) ...
rsync.service is a disabled or a static unit not running, not starting it.
Setting up systemd-resolved (259.9-0ubuntu0.1) ...
Installing new version of config file /etc/systemd/resolved.conf ...
Setting up binutils-x86-64-linux-gnu (2.46-3ubuntu2.1) ...
Setting up libdrm-amdgpu1:amd64 (2.4.134-3~ubuntu0.26.04.1) ...
Setting up ubuntu-pro-client-l10n (38ubuntu0~26.04) ...
Setting up wsl-pro-service (0.1.19ubuntu2.1) ...
Setting up mesa-vulkan-drivers:amd64 (26.2.4-1ubuntu1~26.04.1) ...
Setting up gtk-update-icon-cache (4.22.4+ds-0ubuntu0.2) ...
Setting up systemd-sysv (259.9-0ubuntu0.1) ...
Setting up console-setup (1.237ubuntu3.1) ...
Setting up vim (2:9.1.2141-1ubuntu4.10) ...
Setting up libatk1.0-0t64:amd64 (2.60.4-0ubuntu0.1) ...
Setting up gpg-wks-client (2.4.8-4ubuntu3.2) ...
Setting up libcurl4t64:amd64 (8.18.0-1ubuntu2.8) ...
Setting up bind9-libs:amd64 (1:9.20.24-1ubuntu0.5) ...
Setting up libgirepository-2.0-0:amd64 (2.88.0-1ubuntu0.1) ...
Setting up openssh-client (1:10.2p1-2ubuntu3.8) ...
Setting up libdrm-intel1:amd64 (2.4.134-3~ubuntu0.26.04.1) ...
Setting up libibus-1.0-5:amd64 (1.5.34~rc2-1ubuntu0.1) ...
Setting up libcurl3t64-gnutls:amd64 (8.18.0-1ubuntu2.8) ...
Setting up libglib2.0-bin (2.88.0-1ubuntu0.1) ...
Setting up libpackagekit-glib2-18:amd64 (1.3.4-3ubuntu1.2) ...
Setting up binutils (2.46-3ubuntu2.1) ...
Setting up libnetplan1:amd64 (1.2-1ubuntu5.1) ...
Setting up gir1.2-girepository-3.0:amd64 (2.88.0-1ubuntu0.1) ...
Setting up python3-apport (2.34.1-0ubuntu0.1) ...
Setting up librsvg2-2:amd64 (2.61.3+dfsg-3ubuntu0.1) ...
Setting up gir1.2-packagekitglib-1.0 (1.3.4-3ubuntu1.2) ...
Setting up git (1:2.53.0-1ubuntu1.2) ...
Setting up librsvg2-common:amd64 (2.61.3+dfsg-3ubuntu0.1) ...
Setting up libpam-systemd:amd64 (259.9-0ubuntu0.1) ...
Setting up python3-netplan (1.2-1ubuntu5.1) ...
Setting up libpolkit-agent-1-0:amd64 (127-2ubuntu1.1) ...
Setting up curl (8.18.0-1ubuntu2.8) ...
Setting up netplan-generator (1.2-1ubuntu5.1) ...
Removing 'diversion of /lib/systemd/system-generators/netplan to /lib/systemd/system-generators/netplan.usr-is-merged by netplan-generator'
Setting up ibus-gtk3:amd64 (1.5.34~rc2-1ubuntu0.1) ...
Setting up bind9-host (1:9.20.24-1ubuntu0.5) ...
Setting up libcups2t64:amd64 (2.4.16-1ubuntu1.6) ...
Setting up polkitd (127-2ubuntu1.1) ...
Setting up libatk-bridge2.0-0t64:amd64 (2.60.4-0ubuntu0.1) ...
Setting up snapd (2.78+ubuntu26.04) ...
Installing new version of config file /etc/apparmor.d/usr.lib.snapd.snap-confine.real ...
Created symlink '/etc/systemd/user/sockets.target.wants/snapd.session-agent.socket' → '/usr/lib/systemd/user/snapd.session-agent.socket'.
snapd.failure.service is a disabled or a static unit not running, not starting it.
snapd.gpio-chardev-setup.target is a disabled or a static unit not running, not starting it.
snapd.snap-repair.service is a disabled or a static unit not running, not starting it.
Setting up mesa-libgallium:amd64 (26.2.4-1ubuntu1~26.04.1) ...
Setting up libgbm1:amd64 (26.2.4-1ubuntu1~26.04.1) ...
Setting up libgl1-mesa-dri:amd64 (26.2.4-1ubuntu1~26.04.1) ...
Setting up netplan.io (1.2-1ubuntu5.1) ...
Setting up dbus-user-session (1.16.2-2ubuntu4.1) ...
Setting up libegl-mesa0:amd64 (26.2.4-1ubuntu1~26.04.1) ...
Setting up bind9-dnsutils (1:9.20.24-1ubuntu0.5) ...
Setting up libglx-mesa0:amd64 (26.2.4-1ubuntu1~26.04.1) ...
Setting up ubuntu-minimal (1.570.4) ...
Setting up cloud-init-base (26.2-0ubuntu1~26.04.3) ...
Installing new version of config file /etc/profile.d/Z99-cloud-locale-test.sh ...
Installing new version of config file /etc/profile.d/Z99-cloudinit-warnings.sh ...
Encountered debconf setting for cloud-init-base/datasources.
Setting up cloud-init (26.2-0ubuntu1~26.04.3) ...
Setting up wsl-setup (0.6.3ubuntu~26.04.1) ...
Setting up libheif-plugin-aomdec:amd64 (1.21.2-3ubuntu0.8) ...
Setting up libheif1:amd64 (1.21.2-3ubuntu0.8) ...
Setting up apport (2.34.1-0ubuntu0.1) ...
apport-autoreport.service is a disabled or a static unit not running, not starting it.
Setting up glycin-loaders (2.1.5+ds-0ubuntu0.2) ...
Setting up libglycin-2-0:amd64 (2.1.5+ds-0ubuntu0.2) ...
Setting up libheif-plugin-aomenc:amd64 (1.21.2-3ubuntu0.8) ...
Setting up apport-core-dump-handler (2.34.1-0ubuntu0.1) ...
Setting up glycin-thumbnailers (2.1.5+ds-0ubuntu0.2) ...
Processing triggers for libgtk-3-0t64:amd64 (3.24.52-0ubuntu1) ...
Processing triggers for shared-mime-info (2.4-5build3) ...
Processing triggers for procps (2:4.0.4-9ubuntu1) ...
Processing triggers for libgdk-pixbuf-2.0-0:amd64 (2.44.5+dfsg-4ubuntu1) ...
Processing triggers for sgml-base (1.31+nmu1build1) ...
Processing triggers for debianutils (5.23.2build1) ...
Processing triggers for install-info (7.2-5ubuntu2) ...
Processing triggers for hicolor-icon-theme (0.18-2build1) ...
Processing triggers for libc-bin (2.43-2ubuntu2.8) ...
Processing triggers for man-db (2.13.1-1build1) ...
Processing triggers for libselinux1:amd64 (3.9-4build1) ...
Setting up packagekit (1.3.4-3ubuntu1.2) ...
Setting up software-properties-common (0.120.2) ...
Setting up ubuntu-wsl (1.570.4) ...
harish@Nithin:~$ sudo apt install -y curl wget git nano vim \
net-tools dnsutils traceroute htop tree \
zip unzip
Note, selecting 'bind9-dnsutils' instead of 'dnsutils'
curl is already the newest version (8.18.0-1ubuntu2.8).
curl set to manually installed.
wget is already the newest version (1.25.0-2ubuntu4.4).
wget set to manually installed.
git is already the newest version (1:2.53.0-1ubuntu1.2).
git set to manually installed.
nano is already the newest version (8.7.1-1ubuntu0.1).
nano set to manually installed.
vim is already the newest version (2:9.1.2141-1ubuntu4.10).
vim set to manually installed.
net-tools is already the newest version (2.10-2ubuntu1).
bind9-dnsutils is already the newest version (1:9.20.24-1ubuntu0.5).
traceroute is already the newest version (1:2.1.6-1build1).
tree is already the newest version (2.3.1-1).
zip is already the newest version (3.0-15ubuntu3.1).
unzip is already the newest version (6.0-29ubuntu1).
unzip set to manually installed.
The following package was automatically installed and is no longer required:
  libllvm21
Use 'sudo apt autoremove' to remove it.

Installing:
  htop

Suggested packages:
  lm-sensors  strace

Summary:
  Upgrading: 0, Installing: 1, Removing: 0, Not Upgrading: 0
  Download size: 177 kB
  Space needed: 451 kB / 1023 GB available

Get:1 http://archive.ubuntu.com/ubuntu resolute/main amd64 htop amd64 3.4.1-5build2 [177 kB]
Fetched 177 kB in 2s (109 kB/s)
Selecting previously unselected package htop.
(Reading database ... 36233 files and directories currently installed.)
Preparing to unpack .../htop_3.4.1-5build2_amd64.deb ...
Unpacking htop (3.4.1-5build2) ...
Setting up htop (3.4.1-5build2) ...
Processing triggers for hicolor-icon-theme (0.18-2build1) ...
Processing triggers for man-db (2.13.1-1build1) ...
harish@Nithin:~$ git --version
git version 2.53.0
harish@Nithin:~$ nano --version
 GNU nano, version 8.7.1
 (C) 2026 the Free Software Foundation and various contributors
 Compiled options: --disable-libmagic --enable-utf8
harish@Nithin:~$ curl --version
curl 8.18.0 (x86_64-pc-linux-gnu) libcurl/8.18.0 OpenSSL/3.5.5 zlib/1.3.1 brotli/1.2.0 zstd/1.5.7 libidn2/2.3.8 libpsl/0.21.2 libssh2/1.11.1 nghttp2/1.68.0 librtmp/2.3 mit-krb5/1.22.1 OpenLDAP/2.6.13
Release-Date: 2026-01-07, security patched: 8.18.0-1ubuntu2.8
Protocols: dict file ftp ftps gopher gophers http https imap imaps ipfs ipns ldap ldaps mqtt pop3 pop3s rtmp rtsp scp sftp smb smbs smtp smtps telnet tftp ws wss
Features: alt-svc AsynchDNS brotli GSS-API HSTS HTTP2 HTTPS-proxy IDN IPv6 Kerberos Largefile libz NTLM PSL SPNEGO SSL threadsafe TLS-SRP UnixSockets zstd
harish@Nithin:~$ htop
harish@Nithin:~$ curl -I https://google.com
HTTP/2 301
location: https://www.google.com/
content-type: text/html; charset=UTF-8
content-security-policy-report-only: object-src 'none';base-uri 'self';script-src 'nonce-VbJIWtRCThZ8F1g05DXA1Q' 'strict-dynamic' 'report-sample' 'unsafe-eval' 'unsafe-inline' https: http:;report-uri https://csp.withgoogle.com/csp/gws/other-hp
date: Sun, 13 Dec 2026 13:28:18 GMT
expires: Tue, 12 Jan 2027 13:28:18 GMT
cache-control: public, max-age=2592000
server: gws
content-length: 220
x-xss-protection: 0
x-frame-options: SAMEORIGIN
alt-svc: h3=":443"; ma=2592000,h3-29=":443"; ma=2592000

harish@Nithin:~$ mkdir -p ~/Linux-Server-Administration
harish@Nithin:~$ cd ~/Linux-Server-Administration
harish@Nithin:~/Linux-Server-Administration$ mkdir users permissions backups scripts logs reports
harish@Nithin:~/Linux-Server-Administration$ ls
backups  logs  permissions  reports  scripts  users
harish@Nithin:~/Linux-Server-Administration$ tree ~/Linux-Server-Administration
/home/harish/Linux-Server-Administration
├── backups
├── logs
├── permissions
├── reports
├── scripts
└── users

7 directories, 0 files
harish@Nithin:~/Linux-Server-Administration$ touch users/rahul.txt
harish@Nithin:~/Linux-Server-Administration$ ls users/
rahul.txt
harish@Nithin:~/Linux-Server-Administration$ pwd
ls
ls -l
ls -la
/home/harish/Linux-Server-Administration
backups  logs  permissions  reports  scripts  users
total 24
drwxr-xr-x 2 harish harish 4096 Dec 13 13:28 backups
drwxr-xr-x 2 harish harish 4096 Dec 13 13:28 logs
drwxr-xr-x 2 harish harish 4096 Dec 13 13:28 permissions
drwxr-xr-x 2 harish harish 4096 Dec 13 13:28 reports
drwxr-xr-x 2 harish harish 4096 Dec 13 13:28 scripts
drwxr-xr-x 2 harish harish 4096 Dec 13 13:29 users
total 32
drwxr-xr-x 8 harish harish 4096 Dec 13 13:28 .
drwxr-x--- 8 harish devops 4096 Dec 13 13:28 ..
drwxr-xr-x 2 harish harish 4096 Dec 13 13:28 backups
drwxr-xr-x 2 harish harish 4096 Dec 13 13:28 logs
drwxr-xr-x 2 harish harish 4096 Dec 13 13:28 permissions
drwxr-xr-x 2 harish harish 4096 Dec 13 13:28 reports
drwxr-xr-x 2 harish harish 4096 Dec 13 13:28 scripts
drwxr-xr-x 2 harish harish 4096 Dec 13 13:29 users
harish@Nithin:~/Linux-Server-Administration$ touch server-info.txt
ls -l
total 24
drwxr-xr-x 2 harish harish 4096 Dec 13 13:28 backups
drwxr-xr-x 2 harish harish 4096 Dec 13 13:28 logs
drwxr-xr-x 2 harish harish 4096 Dec 13 13:28 permissions
drwxr-xr-x 2 harish harish 4096 Dec 13 13:28 reports
drwxr-xr-x 2 harish harish 4096 Dec 13 13:28 scripts
-rw-r--r-- 1 harish harish    0 Dec 13 13:31 server-info.txt
drwxr-xr-x 2 harish harish 4096 Dec 13 13:29 users
harish@Nithin:~/Linux-Server-Administration$ echo "Linux Server Administration Project" > server-info.txt
cat server-info.txt
Linux Server Administration Project
harish@Nithin:~/Linux-Server-Administration$ whoami
hostname
uname -r
uptime
pwd
ls -l
harish
Nithin
6.18.33.2-microsoft-standard-WSL2
 13:32:03 up  2:45,  2 users,  load average: 0.02, 0.15, 0.09
/home/harish/Linux-Server-Administration
total 28
drwxr-xr-x 2 harish harish 4096 Dec 13 13:28 backups
drwxr-xr-x 2 harish harish 4096 Dec 13 13:28 logs
drwxr-xr-x 2 harish harish 4096 Dec 13 13:28 permissions
drwxr-xr-x 2 harish harish 4096 Dec 13 13:28 reports
drwxr-xr-x 2 harish harish 4096 Dec 13 13:28 scripts
-rw-r--r-- 1 harish harish   36 Dec 13 13:31 server-info.txt
drwxr-xr-x 2 harish harish 4096 Dec 13 13:29 users
harish@Nithin:~/Linux-Server-Administration$ cd
harish@Nithin:~$ mkdir test-folder
harish@Nithin:~$ touch file1.txt file2.txt file3.txt
harish@Nithin:~$ cp file1.txt file1-backup.txt
harish@Nithin:~$ mv file2.txt renamed-file.txt
harish@Nithin:~$ mv file3.txt test-folder/
harish@Nithin:~$ rm renamed-file.txt
harish@Nithin:~$ rmdir test-folder
rmdir: failed to remove 'test-folder': Directory not empty
harish@Nithin:~$ rm test-folder/file3.txt
rmdir test-folder
harish@Nithin:~$ ls -l
total 16
drwxr-xr-x 8 harish harish 4096 Dec 13 13:31 Linux-Server-Administration
-rw-r--r-- 1 harish harish    0 Oct  3 10:31 a1.txt
-rw-r--r-- 1 harish harish    0 Oct  3 10:31 a2.txt
-rw-r--r-- 1 harish harish    0 Oct  3 10:31 a3.txt
-rw-r--r-- 1 harish harish    0 Oct  3 10:31 a4.txt
-rw-r--r-- 1 harish harish    0 Oct  3 10:31 a5.txt
-rw-r--r-- 1 harish harish   12 Dec 13 11:01 abc
-rw-r--r-- 1 harish harish    0 Dec 13 13:33 file1-backup.txt
-rw-r--r-- 1 harish harish    0 Dec 13 13:33 file1.txt
drwxr-xr-x 4 harish harish 4096 Oct 30 18:33 shell_scripting
drwx------ 3 harish harish 4096 Dec 13 11:54 snap
harish@Nithin:~$ cd ~/Linux-Server-Administration
pwd
/home/harish/Linux-Server-Administration
harish@Nithin:~/Linux-Server-Administration$ mkdir test-folder
touch file1.txt file2.txt file3.txt
cp file1.txt file1-backup.txt
mv file2.txt renamed-file.txt
mv file3.txt test-folder/
harish@Nithin:~/Linux-Server-Administration$ ls -l
ls -l test-folder/
total 32
drwxr-xr-x 2 harish harish 4096 Dec 13 13:28 backups
-rw-r--r-- 1 harish harish    0 Dec 13 13:34 file1-backup.txt
-rw-r--r-- 1 harish harish    0 Dec 13 13:34 file1.txt
drwxr-xr-x 2 harish harish 4096 Dec 13 13:28 logs
drwxr-xr-x 2 harish harish 4096 Dec 13 13:28 permissions
-rw-r--r-- 1 harish harish    0 Dec 13 13:34 renamed-file.txt
drwxr-xr-x 2 harish harish 4096 Dec 13 13:28 reports
drwxr-xr-x 2 harish harish 4096 Dec 13 13:28 scripts
-rw-r--r-- 1 harish harish   36 Dec 13 13:31 server-info.txt
drwxr-xr-x 2 harish harish 4096 Dec 13 13:34 test-folder
drwxr-xr-x 2 harish harish 4096 Dec 13 13:29 users
total 0
-rw-r--r-- 1 harish harish 0 Dec 13 13:34 file3.txt
harish@Nithin:~/Linux-Server-Administration$ rm renamed-file.txt
rm test-folder/file3.txt
rmdir test-folder
harish@Nithin:~/Linux-Server-Administration$ pwd
ls -l
/home/harish/Linux-Server-Administration
total 28
drwxr-xr-x 2 harish harish 4096 Dec 13 13:28 backups
-rw-r--r-- 1 harish harish    0 Dec 13 13:34 file1-backup.txt
-rw-r--r-- 1 harish harish    0 Dec 13 13:34 file1.txt
drwxr-xr-x 2 harish harish 4096 Dec 13 13:28 logs
drwxr-xr-x 2 harish harish 4096 Dec 13 13:28 permissions
drwxr-xr-x 2 harish harish 4096 Dec 13 13:28 reports
drwxr-xr-x 2 harish harish 4096 Dec 13 13:28 scripts
-rw-r--r-- 1 harish harish   36 Dec 13 13:31 server-info.txt
drwxr-xr-x 2 harish harish 4096 Dec 13 13:29 users
harish@Nithin:~/Linux-Server-Administration$ ls -l server-info.txt
-rw-r--r-- 1 harish harish 36 Dec 13 13:31 server-info.txt
harish@Nithin:~/Linux-Server-Administration$ chmod 600 server-info.txt
harish@Nithin:~/Linux-Server-Administration$ ls -l server-info.txt
-rw------- 1 harish harish 36 Dec 13 13:31 server-info.txt
harish@Nithin:~/Linux-Server-Administration$ chmod 644 server-info.txt
harish@Nithin:~/Linux-Server-Administration$ ls -l server-info.txt
chmod 600 server-info.txt
ls -l server-info.txt
chmod 644 server-info.txt
ls -l server-info.txt
-rw-r--r-- 1 harish harish 36 Dec 13 13:31 server-info.txt
-rw------- 1 harish harish 36 Dec 13 13:31 server-info.txt
-rw-r--r-- 1 harish harish 36 Dec 13 13:31 server-info.txt
harish@Nithin:~/Linux-Server-Administration$ ls -l server-info.txt
-rw-r--r-- 1 harish harish 36 Dec 13 13:31 server-info.txt
harish@Nithin:~/Linux-Server-Administration$ nano scripts/hello.sh
harish@Nithin:~/Linux-Server-Administration$ ls -l scripts/hello.sh
-rw-r--r-- 1 harish harish 89 Dec 13 13:37 scripts/hello.sh
harish@Nithin:~/Linux-Server-Administration$ chmod +x scripts/hello.sh
harish@Nithin:~/Linux-Server-Administration$ ls -l scripts/hello.sh
-rwxr-xr-x 1 harish harish 89 Dec 13 13:37 scripts/hello.sh
harish@Nithin:~/Linux-Server-Administration$ bash scripts/hello.sh
Welcome to Linux Server Administration
My username is:
harish
harish@Nithin:~/Linux-Server-Administration$ ls -l scripts/hello.sh
./scripts/hello.sh
-rwxr-xr-x 1 harish harish 89 Dec 13 13:37 scripts/hello.sh
Welcome to Linux Server Administration
My username is:
harish
harish@Nithin:~/Linux-Server-Administration$ ls -l scripts/hello.sh
-rwxr-xr-x 1 harish harish 89 Dec 13 13:37 scripts/hello.sh
harish@Nithin:~/Linux-Server-Administration$ cat /etc/passwd | cut -d: -f1
root
daemon
bin
sys
sync
games
man
lp
mail
news
uucp
proxy
www-data
backup
list
irc
_apt
nobody
systemd-network
dhcpcd
messagebus
syslog
systemd-resolve
_chrony
landscape
polkitd
harish
appu
abc
yashwanth
yashwant
uiui
rekha
shashank
aishu
sumanth
rtyu
rt
harish@Nithin:~/Linux-Server-Administration$ sudo adduser devuser
New password:
Retype new password:
passwd: password updated successfully
Changing the user information for devuser
Enter the new value, or press ENTER for the default
        Full Name []:
        Room Number []:
        Work Phone []:
        Home Phone []:
        Other []:
Is the information correct? [Y/n]
harish@Nithin:~/Linux-Server-Administration$ sudo chown devuser scripts/hello.sh
harish@Nithin:~/Linux-Server-Administration$ ls -l scripts/hello.sh
-rwxr-xr-x 1 devuser harish 89 Dec 13 13:37 scripts/hello.sh
harish@Nithin:~/Linux-Server-Administration$ sudo chown devuser:devuser scripts/hello.sh
harish@Nithin:~/Linux-Server-Administration$ ls -l scripts/hello.sh
-rwxr-xr-x 1 devuser devuser 89 Dec 13 13:37 scripts/hello.sh
harish@Nithin:~/Linux-Server-Administration$ id harish
id devuser
groups harish
groups devuser
uid=1000(harish) gid=1000(harish) groups=1000(harish),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),100(users),1002(z),1004(p),1006(devops)
uid=1018(devuser) gid=1018(devuser) groups=1018(devuser),100(users)
harish : harish adm cdrom sudo dip plugdev users z p devops
devuser : devuser users
harish@Nithin:~/Linux-Server-Administration$ getent group devuser
devuser:x:1018:
harish@Nithin:~/Linux-Server-Administration$ sudo groupadd developers
harish@Nithin:~/Linux-Server-Administration$ getent group developers
developers:x:1019:
harish@Nithin:~/Linux-Server-Administration$ sudo usermod -aG developers devuser
harish@Nithin:~/Linux-Server-Administration$ id devuser
groups devuser
uid=1018(devuser) gid=1018(devuser) groups=1018(devuser),100(users),1019(developers)
devuser : devuser users developers
harish@Nithin:~/Linux-Server-Administration$ sudo mkdir /opt/company-project
harish@Nithin:~/Linux-Server-Administration$ sudo chown root:developers /opt/company-project
harish@Nithin:~/Linux-Server-Administration$ sudo chmod 770 /opt/company-project
harish@Nithin:~/Linux-Server-Administration$ ls -ld /opt/company-project
drwxrwx--- 2 root developers 4096 Dec 13 13:41 /opt/company-project
harish@Nithin:~/Linux-Server-Administration$ id devuser
ls -ld /opt/company-project
uid=1018(devuser) gid=1018(devuser) groups=1018(devuser),100(users),1019(developers)
drwxrwx--- 2 root developers 4096 Dec 13 13:41 /opt/company-project
harish@Nithin:~/Linux-Server-Administration$ sudo su - devuser
Welcome to Ubuntu 26.04.1 LTS (GNU/Linux 6.18.33.2-microsoft-standard-WSL2 x86_64)

 * Documentation:  https://docs.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Sun Dec 13 13:42:17 UTC 2026

  System load:  0.02                Processes:             75
  Usage of /:   0.3% of 1006.85GB   Users logged in:       3
  Memory usage: 7%                  IPv4 address for eth0: 172.29.206.137
  Swap usage:   0%

 * Canonical Workshop gives developers fast, composable, reproducible, and
   secure developer environments that are perfect for agentic workflows.

   https://ubuntu.com/workshop

This message is shown once a day. To disable it please create the
/home/devuser/.hushlogin file.
devuser@Nithin:~$ whoami
devuser
devuser@Nithin:~$ touch /opt/company-project/developer-file.txt
devuser@Nithin:~$ ls -l /opt/company-project
total 0
-rw-rw-r-- 1 devuser devuser 0 Dec 13 13:42 developer-file.txt
devuser@Nithin:~$ exit
logout
harish@Nithin:~/Linux-Server-Administration$ ls -l /opt/company-project
ls: cannot open directory '/opt/company-project': Permission denied
harish@Nithin:~/Linux-Server-Administration$ sudo chmod 777 /opt/company-project/
harish@Nithin:~/Linux-Server-Administration$ ls -l /opt/company-project
total 0
-rw-rw-r-- 1 devuser devuser 0 Dec 13 13:42 developer-file.txt
harish@Nithin:~/Linux-Server-Administration$ whoami
ls -l /opt/company-project
harish
total 0
-rw-rw-r-- 1 devuser devuser 0 Dec 13 13:42 developer-file.txt
harish@Nithin:~/Linux-Server-Administration$ sudo chmod 2770 /opt/company-project
harish@Nithin:~/Linux-Server-Administration$ ls -ld /opt/company-project
drwxrws--- 2 root developers 4096 Dec 13 13:42 /opt/company-project
harish@Nithin:~/Linux-Server-Administration$ sudo su - devuser
devuser@Nithin:~$ touch /opt/company-project/test-group.txt
devuser@Nithin:~$ ls -l /opt/company-project
total 0
-rw-rw-r-- 1 devuser devuser    0 Dec 13 13:42 developer-file.txt
-rw-rw-r-- 1 devuser developers 0 Dec 13 13:44 test-group.txt
devuser@Nithin:~$ exit
logout
harish@Nithin:~/Linux-Server-Administration$ ls -l /opt/company-project
ls: cannot open directory '/opt/company-project': Permission denied
harish@Nithin:~/Linux-Server-Administration$ ls -ld /opt/company-project
ls -l /opt/company-project
drwxrws--- 2 root developers 4096 Dec 13 13:44 /opt/company-project
ls: cannot open directory '/opt/company-project': Permission denied
harish@Nithin:~/Linux-Server-Administration$ sudo su - devuser
devuser@Nithin:~$ touch /opt/company-project/test-group.txt
ls -l /opt/company-project
total 0
-rw-rw-r-- 1 devuser devuser    0 Dec 13 13:42 developer-file.txt
-rw-rw-r-- 1 devuser developers 0 Dec 13 13:46 test-group.txt
devuser@Nithin:~$ exit
logout
harish@Nithin:~/Linux-Server-Administration$ sudo su - devuser
touch /opt/company-project/test-group.txt
ls -l /opt/company-project
devuser@Nithin:~$ touch /opt/company-project/test-group.txt
devuser@Nithin:~$ ls
devuser@Nithin:~$ ls -l /opt/company-project
total 0
-rw-rw-r-- 1 devuser devuser    0 Dec 13 13:42 developer-file.txt
-rw-rw-r-- 1 devuser developers 0 Dec 13 13:47 test-group.txt
devuser@Nithin:~$ exit
logout
touch: setting times of '/opt/company-project/test-group.txt': Permission denied
ls: cannot open directory '/opt/company-project': Permission denied
harish@Nithin:~/Linux-Server-Administration$ ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet 10.255.255.254/32 brd 10.255.255.254 scope global lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host proto kernel_lo
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 00:15:5d:29:79:2b brd ff:ff:ff:ff:ff:ff
    altname enx00155d29792b
    inet 172.29.206.137/20 brd 172.29.207.255 scope global eth0
       valid_lft forever preferred_lft forever
    inet6 fe80::215:5dff:fe29:792b/64 scope link proto kernel_ll
       valid_lft forever preferred_lft forever
harish@Nithin:~/Linux-Server-Administration$ ip link show
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN mode DEFAULT group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP mode DEFAULT group default qlen 1000
    link/ether 00:15:5d:29:79:2b brd ff:ff:ff:ff:ff:ff
    altname enx00155d29792b
harish@Nithin:~/Linux-Server-Administration$ ping -c 4 google.com
PING google.com (142.251.222.174) 56(84) bytes of data.
64 bytes from pnmaaa-an-in-f14.1e100.net (142.251.222.174): icmp_seq=1 ttl=112 time=55.8 ms
64 bytes from pnmaaa-an-in-f14.1e100.net (142.251.222.174): icmp_seq=2 ttl=112 time=54.5 ms
64 bytes from pnmaaa-an-in-f14.1e100.net (142.251.222.174): icmp_seq=3 ttl=112 time=49.1 ms
64 bytes from pnmaaa-an-in-f14.1e100.net (142.251.222.174): icmp_seq=4 ttl=112 time=49.9 ms

--- google.com ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3004ms
rtt min/avg/max/mdev = 49.053/52.331/55.827/2.904 ms
harish@Nithin:~/Linux-Server-Administration$ nslookup google.com
Server:         10.255.255.254
Address:        10.255.255.254#53

Non-authoritative answer:
Name:   google.com
Address: 142.251.222.174
Name:   google.com
Address: 2404:6800:4007:833::200e

harish@Nithin:~/Linux-Server-Administration$ ip route
default via 172.29.192.1 dev eth0 proto kernel
172.29.192.0/20 dev eth0 proto kernel scope link src 172.29.206.137
harish@Nithin:~/Linux-Server-Administration$ ip addr
ping -c 4 google.com
ip route
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet 10.255.255.254/32 brd 10.255.255.254 scope global lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host proto kernel_lo
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 00:15:5d:29:79:2b brd ff:ff:ff:ff:ff:ff
    altname enx00155d29792b
    inet 172.29.206.137/20 brd 172.29.207.255 scope global eth0
       valid_lft forever preferred_lft forever
    inet6 fe80::215:5dff:fe29:792b/64 scope link proto kernel_ll
       valid_lft forever preferred_lft forever
PING google.com (142.251.222.174) 56(84) bytes of data.
64 bytes from pnmaaa-an-in-f14.1e100.net (142.251.222.174): icmp_seq=1 ttl=112 time=69.5 ms
64 bytes from pnmaaa-an-in-f14.1e100.net (142.251.222.174): icmp_seq=2 ttl=112 time=58.1 ms
64 bytes from pnmaaa-an-in-f14.1e100.net (142.251.222.174): icmp_seq=3 ttl=112 time=66.4 ms
64 bytes from pnmaaa-an-in-f14.1e100.net (142.251.222.174): icmp_seq=4 ttl=112 time=58.4 ms

--- google.com ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3003ms
rtt min/avg/max/mdev = 58.140/63.119/69.513/4.957 ms
default via 172.29.192.1 dev eth0 proto kernel
172.29.192.0/20 dev eth0 proto kernel scope link src 172.29.206.137
harish@Nithin:~/Linux-Server-Administration$ traceroute -m 10 -q 1 -w 2 google.com
traceroute to google.com (142.251.106.100), 10 hops max, 60 byte packets
 1  Nithin.mshome.net (172.29.192.1)  0.724 ms
 2  10.234.199.103 (10.234.199.103)  5.149 ms
 3  *
 4  *
 5  *
 6  172.27.249.163 (172.27.249.163)  51.066 ms
 7  192.168.65.142 (192.168.65.142)  51.032 ms
 8  *
 9  *
10  cm-in-f100.1e100.net (142.251.106.100)  74.254 ms
harish@Nithin:~/Linux-Server-Administration$ dig google.com

; <<>> DiG 9.20.24-1ubuntu0.5-Ubuntu <<>> google.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 22259
;; flags: qr rd ra ad; QUERY: 1, ANSWER: 6, AUTHORITY: 0, ADDITIONAL: 0

;; QUESTION SECTION:
;google.com.                    IN      A

;; ANSWER SECTION:
google.com.             212     IN      A       142.251.106.100
google.com.             212     IN      A       142.251.106.101
google.com.             212     IN      A       142.251.106.102
google.com.             212     IN      A       142.251.106.138
google.com.             212     IN      A       142.251.106.113
google.com.             212     IN      A       142.251.106.139

;; Query time: 15 msec
;; SERVER: 10.255.255.254#53(10.255.255.254) (UDP)
;; WHEN: Sun Dec 13 13:51:22 UTC 2026
;; MSG SIZE  rcvd: 124

harish@Nithin:~/Linux-Server-Administration$ dig +short google.com
142.251.106.113
142.251.106.139
142.251.106.100
142.251.106.101
142.251.106.102
142.251.106.138
harish@Nithin:~/Linux-Server-Administration$ dig google.com AAAA

; <<>> DiG 9.20.24-1ubuntu0.5-Ubuntu <<>> google.com AAAA
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 28619
;; flags: qr rd ra ad; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 0

;; QUESTION SECTION:
;google.com.                    IN      AAAA

;; ANSWER SECTION:
google.com.             36      IN      AAAA    2404:6800:4007:833::200e

;; Query time: 15 msec
;; SERVER: 10.255.255.254#53(10.255.255.254) (UDP)
;; WHEN: Sun Dec 13 13:51:42 UTC 2026
;; MSG SIZE  rcvd: 56

harish@Nithin:~/Linux-Server-Administration$ ping -c 4 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=112 time=43.4 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=112 time=54.2 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=112 time=51.2 ms
64 bytes from 8.8.8.8: icmp_seq=4 ttl=112 time=50.2 ms

--- 8.8.8.8 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3006ms
rtt min/avg/max/mdev = 43.413/49.754/54.234/3.954 ms
harish@Nithin:~/Linux-Server-Administration$ dig google.com

; <<>> DiG 9.20.24-1ubuntu0.5-Ubuntu <<>> google.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 44393
;; flags: qr rd ra ad; QUERY: 1, ANSWER: 6, AUTHORITY: 0, ADDITIONAL: 0

;; QUESTION SECTION:
;google.com.                    IN      A

;; ANSWER SECTION:
google.com.             177     IN      A       142.251.106.102
google.com.             177     IN      A       142.251.106.138
google.com.             177     IN      A       142.251.106.113
google.com.             177     IN      A       142.251.106.139
google.com.             177     IN      A       142.251.106.100
google.com.             177     IN      A       142.251.106.101

;; Query time: 27 msec
;; SERVER: 10.255.255.254#53(10.255.255.254) (UDP)
;; WHEN: Sun Dec 13 13:51:57 UTC 2026
;; MSG SIZE  rcvd: 124

harish@Nithin:~/Linux-Server-Administration$ traceroute -m 10 -q 1 -w 2 google.com
traceroute to google.com (142.251.106.101), 10 hops max, 60 byte packets
 1  Nithin.mshome.net (172.29.192.1)  0.479 ms
 2  10.234.199.103 (10.234.199.103)  7.673 ms
 3  *
 4  *
 5  *
 6  172.27.249.163 (172.27.249.163)  52.155 ms
 7  192.168.65.144 (192.168.65.144)  52.149 ms
 8  *
 9  *
10  cm-in-f101.1e100.net (142.251.106.101)  80.178 ms
harish@Nithin:~/Linux-Server-Administration$ dig google.com

; <<>> DiG 9.20.24-1ubuntu0.5-Ubuntu <<>> google.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 6469
;; flags: qr rd ra ad; QUERY: 1, ANSWER: 6, AUTHORITY: 0, ADDITIONAL: 0

;; QUESTION SECTION:
;google.com.                    IN      A

;; ANSWER SECTION:
google.com.             160     IN      A       142.251.106.139
google.com.             160     IN      A       142.251.106.100
google.com.             160     IN      A       142.251.106.101
google.com.             160     IN      A       142.251.106.102
google.com.             160     IN      A       142.251.106.138
google.com.             160     IN      A       142.251.106.113

;; Query time: 19 msec
;; SERVER: 10.255.255.254#53(10.255.255.254) (UDP)
;; WHEN: Sun Dec 13 13:52:14 UTC 2026
;; MSG SIZE  rcvd: 124

harish@Nithin:~/Linux-Server-Administration$ dig +short google.com
142.251.106.138
142.251.106.113
142.251.106.139
142.251.106.100
142.251.106.101
142.251.106.102
harish@Nithin:~/Linux-Server-Administration$ dig google.com AAAA

; <<>> DiG 9.20.24-1ubuntu0.5-Ubuntu <<>> google.com AAAA
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 5458
;; flags: qr rd ra; QUERY: 1, ANSWER: 4, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1280
;; QUESTION SECTION:
;google.com.                    IN      AAAA

;; ANSWER SECTION:
google.com.             150     IN      AAAA    2404:6800:4000:1010::66
google.com.             150     IN      AAAA    2404:6800:4000:1010::64
google.com.             150     IN      AAAA    2404:6800:4000:1010::71
google.com.             150     IN      AAAA    2404:6800:4000:1010::8b

;; Query time: 51 msec
;; SERVER: 10.255.255.254#53(10.255.255.254) (UDP)
;; WHEN: Sun Dec 13 13:52:23 UTC 2026
;; MSG SIZE  rcvd: 151

harish@Nithin:~/Linux-Server-Administration$ ss -tuln
Netid    State     Recv-Q    Send-Q        Local Address:Port       Peer Address:Port
udp      UNCONN    0         0                127.0.0.54:53              0.0.0.0:*
udp      UNCONN    0         0             127.0.0.53%lo:53              0.0.0.0:*
udp      UNCONN    0         0            10.255.255.254:53              0.0.0.0:*
udp      UNCONN    0         0                 127.0.0.1:323             0.0.0.0:*
udp      UNCONN    0         0                 127.0.0.1:323             0.0.0.0:*
udp      UNCONN    0         0                     [::1]:323                [::]:*
udp      UNCONN    0         0                     [::1]:323                [::]:*
tcp      LISTEN    0         1000         10.255.255.254:53              0.0.0.0:*
tcp      LISTEN    0         4096             127.0.0.54:53              0.0.0.0:*
tcp      LISTEN    0         511                 0.0.0.0:80              0.0.0.0:*
tcp      LISTEN    0         4096          127.0.0.53%lo:53              0.0.0.0:*
tcp      LISTEN    0         511                    [::]:80                 [::]:*
harish@Nithin:~/Linux-Server-Administration$ netstat -tuln
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State
tcp        0      0 10.255.255.254:53       0.0.0.0:*               LISTEN
tcp        0      0 127.0.0.54:53           0.0.0.0:*               LISTEN
tcp        0      0 0.0.0.0:80              0.0.0.0:*               LISTEN
tcp        0      0 127.0.0.53:53           0.0.0.0:*               LISTEN
tcp6       0      0 :::80                   :::*                    LISTEN
udp        0      0 127.0.0.54:53           0.0.0.0:*
udp        0      0 127.0.0.53:53           0.0.0.0:*
udp        0      0 10.255.255.254:53       0.0.0.0:*
udp        0      0 127.0.0.1:323           0.0.0.0:*
udp        0      0 127.0.0.1:323           0.0.0.0:*
udp6       0      0 ::1:323                 :::*
udp6       0      0 ::1:323                 :::*
harish@Nithin:~/Linux-Server-Administration$ sudo apt install net-tools -y
net-tools is already the newest version (2.10-2ubuntu1).
The following package was automatically installed and is no longer required:
  libllvm21
Use 'sudo apt autoremove' to remove it.

Summary:
  Upgrading: 0, Installing: 0, Removing: 0, Not Upgrading: 0
harish@Nithin:~/Linux-Server-Administration$ curl -I https://google.com
HTTP/2 301
location: https://www.google.com/
content-type: text/html; charset=UTF-8
content-security-policy-report-only: object-src 'none';base-uri 'self';script-src 'nonce-6dnHkEvuGl6avF9dQpjKGg' 'strict-dynamic' 'report-sample' 'unsafe-eval' 'unsafe-inline' https: http:;report-uri https://csp.withgoogle.com/csp/gws/other-hp
date: Sun, 13 Dec 2026 13:54:13 GMT
expires: Tue, 12 Jan 2027 13:54:13 GMT
cache-control: public, max-age=2592000
server: gws
content-length: 220
x-xss-protection: 0
x-frame-options: SAMEORIGIN
alt-svc: h3=":443"; ma=2592000,h3-29=":443"; ma=2592000

harish@Nithin:~/Linux-Server-Administration$ curl -I https://github.com
HTTP/2 200
date: Sun, 13 Dec 2026 13:54:16 GMT
content-type: text/html; charset=utf-8
vary: X-PJAX, X-PJAX-Container, Turbo-Visit, Turbo-Frame, X-Requested-With, X-GitHub-Client-Version, Accept-Language, Accept, Sec-Fetch-Site,Accept-Encoding, Accept, X-Requested-With
content-language: en-US
etag: W/"89cafa959f385dfc0701327de30aa9e5"
cache-control: max-age=0, private, must-revalidate
strict-transport-security: max-age=31536000; includeSubdomains; preload
x-frame-options: deny
x-content-type-options: nosniff
x-xss-protection: 0
referrer-policy: origin-when-cross-origin, strict-origin-when-cross-origin
content-security-policy: default-src 'none'; base-uri 'self'; child-src github.githubassets.com github.com/assets-cdn/worker/ github.com/assets/ gist.github.com/assets-cdn/worker/; connect-src 'self' uploads.github.com www.githubstatus.com collector.github.com raw.githubusercontent.com api.github.com github-cloud.s3.amazonaws.com github-production-repository-file-5c1aeb.s3.amazonaws.com github-production-upload-manifest-file-7fdce7.s3.amazonaws.com github-production-user-asset-6210df.s3.amazonaws.com *.rel.tunnels.api.visualstudio.com wss://*.rel.tunnels.api.visualstudio.com github.githubassets.com objects-origin.githubusercontent.com copilot-proxy.githubusercontent.com proxy.individual.githubcopilot.com proxy.business.githubcopilot.com proxy.enterprise.githubcopilot.com *.actions.githubusercontent.com wss://*.actions.githubusercontent.com productionresultssa0.blob.core.windows.net productionresultssa1.blob.core.windows.net productionresultssa2.blob.core.windows.net productionresultssa3.blob.core.windows.net productionresultssa4.blob.core.windows.net productionresultssa5.blob.core.windows.net productionresultssa6.blob.core.windows.net productionresultssa7.blob.core.windows.net productionresultssa8.blob.core.windows.net productionresultssa9.blob.core.windows.net productionresultssa10.blob.core.windows.net productionresultssa11.blob.core.windows.net productionresultssa12.blob.core.windows.net productionresultssa13.blob.core.windows.net productionresultssa14.blob.core.windows.net productionresultssa15.blob.core.windows.net productionresultssa16.blob.core.windows.net productionresultssa17.blob.core.windows.net productionresultssa18.blob.core.windows.net productionresultssa19.blob.core.windows.net productionresultssa30.blob.core.windows.net productionresultssa31.blob.core.windows.net productionresultssa32.blob.core.windows.net github-production-repository-image-32fea6.s3.amazonaws.com github-production-release-asset-2e65be.s3.amazonaws.com insights.github.com wss://alive.github.com wss://alive-staging.github.com api.githubcopilot.com api.individual.githubcopilot.com api.business.githubcopilot.com api.enterprise.githubcopilot.com wss://*.wps.githubcopilot.com wss://production-copilot-host.webpubsub.azure.com wss://production-copilot-host-centralus.webpubsub.azure.com wss://production-copilot-host-centralus-02.webpubsub.azure.com wss://production-copilot-host-westus.webpubsub.azure.com wss://production-copilot-host-westus3.webpubsub.azure.com wss://production-copilot-host-eastasia.webpubsub.azure.com wss://production-copilot-host-austriaeast.webpubsub.azure.com api.github.com/cmc_internal/api/ edge.fullstory.com rs.fullstory.com; font-src github.githubassets.com; form-action 'self' github.com gist.github.com copilot-workspace.githubnext.com objects-origin.githubusercontent.com; frame-ancestors 'none'; frame-src viewscreen.githubusercontent.com notebooks.githubusercontent.com www.youtube-nocookie.com; img-src 'self' data: blob: github.githubassets.com media.githubusercontent.com camo.githubusercontent.com identicons.github.com avatars.githubusercontent.com private-avatars.githubusercontent.com github-cloud.s3.amazonaws.com objects.githubusercontent.com release-assets.githubusercontent.com secured-user-images.githubusercontent.com user-images.githubusercontent.com private-user-images.githubusercontent.com opengraph.githubassets.com repository-images.githubusercontent.com marketplace-screenshots.githubusercontent.com copilotprodattachments.blob.core.windows.net/github-production-copilot-attachments/ github-production-user-asset-6210df.s3.amazonaws.com customer-stories-feed.github.com spotlights-feed.github.com explore-feed.github.com *.googleusercontent.com objects-origin.githubusercontent.com *.githubusercontent.com images.ctfassets.net/8aevphvgewt8/; manifest-src 'self'; media-src github.com user-images.githubusercontent.com secured-user-images.githubusercontent.com private-user-images.githubusercontent.com github-production-user-asset-6210df.s3.amazonaws.com gist.github.com github.githubassets.com assets.ctfassets.net/8aevphvgewt8/ videos.ctfassets.net/8aevphvgewt8/; script-src github.githubassets.com 'sha256-+D3+LhYz9bZBtsazCRSPxwl8FU0FMniY0oHhrensE04='; style-src 'unsafe-inline' github.githubassets.com; upgrade-insecure-requests; worker-src github.githubassets.com github.com/assets-cdn/worker/ github.com/assets/ gist.github.com/assets-cdn/worker/
server: github.com
accept-ranges: bytes
set-cookie: _gh_sess=8B0lD4uZyhwSw%2F5H5TAGG6MkSFetZtcbkTScnHhfR23GVMkrmqqZbCGQ8LLVLWpBGztANT6zJHguQ7kSZg3bS3hS12JYga%2Bbne3zZLXxmdy9%2B3NNXKypNngmm62pigTmKtEMqcCdjjAKKe9DMOWjR36mBW9qxtsmlCW89RJYNNddBAyN6c9vFEz5fHmstAzLta30D3SSk17S2PGcFZhpmMFh%2FVFtxu%2BqaxfCsXnCDqFB5DDpkStJRQM53vFGuEe0txr3yW0vbT17f0rcWBtAvQ%3D%3D--ch2F9qIydzHlzMtK--vjUZ6FBI2GRmnd4lKOh7AA%3D%3D; path=/; HttpOnly; secure; SameSite=Lax
set-cookie: _octo=GH1.1.1918961931.1797170061; expires=Mon, 13 Dec 2027 13:54:21 GMT; domain=.github.com; path=/; secure; SameSite=Lax
set-cookie: logged_in=no; expires=Mon, 13 Dec 2027 13:54:21 GMT; domain=.github.com; path=/; HttpOnly; secure; SameSite=Lax
x-github-request-id: E788:0CCB:C29115:137E415:6B1EA38D
x-github-edge-region: centralindia

harish@Nithin:~/Linux-Server-Administration$ sudo ss -ltnp 'sport = :80'
State      Recv-Q     Send-Q         Local Address:Port           Peer Address:Port     Process
LISTEN     0          511                  0.0.0.0:80                  0.0.0.0:*         users:(("nginx",pid=11236,fd=5),("nginx",pid=11235,fd=5),("nginx",pid=11234,fd=5),("nginx",pid=11233,fd=5),("nginx",pid=11232,fd=5),("nginx",pid=11231,fd=5),("nginx",pid=11230,fd=5),("nginx",pid=11229,fd=5),("nginx",pid=11228,fd=5),("nginx",pid=11227,fd=5),("nginx",pid=11226,fd=5),("nginx",pid=11225,fd=5),("nginx",pid=11223,fd=5))
LISTEN     0          511                     [::]:80                     [::]:*         users:(("nginx",pid=11236,fd=6),("nginx",pid=11235,fd=6),("nginx",pid=11234,fd=6),("nginx",pid=11233,fd=6),("nginx",pid=11232,fd=6),("nginx",pid=11231,fd=6),("nginx",pid=11230,fd=6),("nginx",pid=11229,fd=6),("nginx",pid=11228,fd=6),("nginx",pid=11227,fd=6),("nginx",pid=11226,fd=6),("nginx",pid=11225,fd=6),("nginx",pid=11223,fd=6))
harish@Nithin:~/Linux-Server-Administration$ curl -I http://localhost
HTTP/1.1 200 OK
Server: nginx/1.28.3 (Ubuntu)
Date: Sun, 13 Dec 2026 13:56:18 GMT
Content-Type: text/html
Content-Length: 615
Last-Modified: Sat, 03 Oct 2026 10:32:33 GMT
Connection: keep-alive
ETag: "6ac0d9c1-267"
Accept-Ranges: bytes

harish@Nithin:~/Linux-Server-Administration$ nginx -v
nginx version: nginx/1.28.3 (Ubuntu)
harish@Nithin:~/Linux-Server-Administration$ sudo ss -ltnp 'sport = :80'
curl -I http://localhost
nginx -v
State      Recv-Q     Send-Q         Local Address:Port           Peer Address:Port     Process
LISTEN     0          511                  0.0.0.0:80                  0.0.0.0:*         users:(("nginx",pid=11236,fd=5),("nginx",pid=11235,fd=5),("nginx",pid=11234,fd=5),("nginx",pid=11233,fd=5),("nginx",pid=11232,fd=5),("nginx",pid=11231,fd=5),("nginx",pid=11230,fd=5),("nginx",pid=11229,fd=5),("nginx",pid=11228,fd=5),("nginx",pid=11227,fd=5),("nginx",pid=11226,fd=5),("nginx",pid=11225,fd=5),("nginx",pid=11223,fd=5))
LISTEN     0          511                     [::]:80                     [::]:*         users:(("nginx",pid=11236,fd=6),("nginx",pid=11235,fd=6),("nginx",pid=11234,fd=6),("nginx",pid=11233,fd=6),("nginx",pid=11232,fd=6),("nginx",pid=11231,fd=6),("nginx",pid=11230,fd=6),("nginx",pid=11229,fd=6),("nginx",pid=11228,fd=6),("nginx",pid=11227,fd=6),("nginx",pid=11226,fd=6),("nginx",pid=11225,fd=6),("nginx",pid=11223,fd=6))
HTTP/1.1 200 OK
Server: nginx/1.28.3 (Ubuntu)
Date: Sun, 13 Dec 2026 13:56:30 GMT
Content-Type: text/html
Content-Length: 615
Last-Modified: Sat, 03 Oct 2026 10:32:33 GMT
Connection: keep-alive
ETag: "6ac0d9c1-267"
Accept-Ranges: bytes

nginx version: nginx/1.28.3 (Ubuntu)
harish@Nithin:~/Linux-Server-Administration$ ls -l /etc/nginx/
total 68
drwxr-xr-x 2 root root 4096 Sep  6 22:21 conf.d
-rw-r--r-- 1 root root 1125 Mar 27  2026 fastcgi.conf
-rw-r--r-- 1 root root 1126 Mar 27  2026 fastcgi_params
-rw-r--r-- 1 root root 2837 Mar 27  2026 koi-utf
-rw-r--r-- 1 root root 2223 Mar 27  2026 koi-win
-rw-r--r-- 1 root root 5527 Mar 27  2026 mime.types
drwxr-xr-x 2 root root 4096 Sep  6 22:21 modules-available
drwxr-xr-x 2 root root 4096 Sep  6 22:21 modules-enabled
-rw-r--r-- 1 root root 1547 Mar 27  2026 nginx.conf
-rw-r--r-- 1 root root  204 Mar 27  2026 proxy_params
-rw-r--r-- 1 root root  704 Mar 27  2026 scgi_params
drwxr-xr-x 2 root root 4096 Dec 13 13:25 sites-available
drwxr-xr-x 2 root root 4096 Oct  3 10:32 sites-enabled
drwxr-xr-x 2 root root 4096 Dec 13 13:25 snippets
-rw-r--r-- 1 root root  733 Mar 27  2026 uwsgi_params
-rw-r--r-- 1 root root 3071 Mar 27  2026 win-utf
harish@Nithin:~/Linux-Server-Administration$ ls -l /var/www/html/
total 4
-rw-r--r-- 1 root root 615 Oct  3 10:32 index.nginx-debian.html
harish@Nithin:~/Linux-Server-Administration$ cat /var/www/html/index.nginx-debian.html
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and
working. Further configuration is required.</p>

<p>For online documentation and support please refer to
<a href="http://nginx.org/">nginx.org</a>.<br/>
Commercial support is available at
<a href="http://nginx.com/">nginx.com</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
harish@Nithin:~/Linux-Server-Administration$ sudo cp /var/www/html/index.nginx-debian.html \
/var/www/html/index.nginx-debian.html.backup
harish@Nithin:~/Linux-Server-Administration$ sudo nano /var/www/html/index.html
harish@Nithin:~/Linux-Server-Administration$ sudo nginx -t
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
harish@Nithin:~/Linux-Server-Administration$ curl http://localhost
<!DOCTYPE html>
<html>
<head>
    <title>Linux Server Administration</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f2f4f8;
            text-align: center;
            padding: 50px;
        }

        h1 {
            color: #1f4e79;
        }

        .container {
            background: white;
            padding: 30px;
            border-radius: 10px;
            max-width: 700px;
            margin: auto;
        }
    </style>
</head>

<body>
    <div class="container">
        <h1>Linux Server Administration</h1>

        <h2>My First Nginx Web Server</h2>

        <p>Welcome to my Linux server administration project.</p>

        <p>Server: Ubuntu Linux</p>
        <p>Web Server: Nginx</p>
        <p>HTTP Port: 80</p>

        <h3>Status: Server Running Successfully</h3>
    </div>
</body>
</html>
harish@Nithin:~/Linux-Server-Administration$ curl -I http://localhost
HTTP/1.1 200 OK
Server: nginx/1.28.3 (Ubuntu)
Date: Sun, 13 Dec 2026 14:03:04 GMT
Content-Type: text/html
Content-Length: 880
Last-Modified: Sun, 13 Dec 2026 14:01:44 GMT
Connection: keep-alive
ETag: "6b1ea548-370"
Accept-Ranges: bytes

harish@Nithin:~/Linux-Server-Administration$ sudo nginx -t
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
harish@Nithin:~/Linux-Server-Administration$ /etc/nginx/
-bash: /etc/nginx/: Is a directory
harish@Nithin:~/Linux-Server-Administration$ ls -l /etc/nginx/
total 68
drwxr-xr-x 2 root root 4096 Sep  6 22:21 conf.d
-rw-r--r-- 1 root root 1125 Mar 27  2026 fastcgi.conf
-rw-r--r-- 1 root root 1126 Mar 27  2026 fastcgi_params
-rw-r--r-- 1 root root 2837 Mar 27  2026 koi-utf
-rw-r--r-- 1 root root 2223 Mar 27  2026 koi-win
-rw-r--r-- 1 root root 5527 Mar 27  2026 mime.types
drwxr-xr-x 2 root root 4096 Sep  6 22:21 modules-available
drwxr-xr-x 2 root root 4096 Sep  6 22:21 modules-enabled
-rw-r--r-- 1 root root 1547 Mar 27  2026 nginx.conf
-rw-r--r-- 1 root root  204 Mar 27  2026 proxy_params
-rw-r--r-- 1 root root  704 Mar 27  2026 scgi_params
drwxr-xr-x 2 root root 4096 Dec 13 13:25 sites-available
drwxr-xr-x 2 root root 4096 Oct  3 10:32 sites-enabled
drwxr-xr-x 2 root root 4096 Dec 13 13:25 snippets
-rw-r--r-- 1 root root  733 Mar 27  2026 uwsgi_params
-rw-r--r-- 1 root root 3071 Mar 27  2026 win-utf
harish@Nithin:~/Linux-Server-Administration$ sudo cat /etc/nginx/nginx.conf
user www-data;
worker_processes auto;
worker_cpu_affinity auto;
pid /run/nginx.pid;
error_log /var/log/nginx/error.log;
include /etc/nginx/modules-enabled/*.conf;

events {
        worker_connections 768;
        # multi_accept on;
}

http {

        ##
        # Basic Settings
        ##

        sendfile on;
        tcp_nopush on;
        types_hash_max_size 2048;
        server_tokens build; # Recommended practice is to turn this off

        # server_names_hash_bucket_size 64;
        # server_name_in_redirect off;

        include /etc/nginx/mime.types;
        default_type application/octet-stream;

        ##
        # SSL Settings
        ##

        ssl_protocols TLSv1.2 TLSv1.3; # Dropping SSLv3 (POODLE), TLS 1.0, 1.1
        ssl_prefer_server_ciphers off; # Don't force server cipher order.

        ##
        # Logging Settings
        ##

        access_log /var/log/nginx/access.log;

        ##
        # Gzip Settings
        ##

        gzip on;

        # gzip_vary on;
        # gzip_proxied any;
        # gzip_comp_level 6;
        # gzip_buffers 16 8k;
        # gzip_http_version 1.1;
        # gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;

        ##
        # Virtual Host Configs
        ##

        include /etc/nginx/conf.d/*.conf;
        include /etc/nginx/sites-enabled/*;
}


#mail {
#       # See sample authentication script at:
#       # http://wiki.nginx.org/ImapAuthenticateWithApachePhpScript
#
#       # auth_http localhost/auth.php;
#       # pop3_capabilities "TOP" "USER";
#       # imap_capabilities "IMAP4rev1" "UIDPLUS";
#
#       server {
#               listen     localhost:110;
#               protocol   pop3;
#               proxy      on;
#       }
#
#       server {
#               listen     localhost:143;
#               protocol   imap;
#               proxy      on;
#       }
#}
harish@Nithin:~/Linux-Server-Administration$ ls -l /etc/nginx/sites-available/
total 4
-rw-r--r-- 1 root root 2412 Mar 27  2026 default
harish@Nithin:~/Linux-Server-Administration$ ls -l /etc/nginx/sites-enabled/
total 0
lrwxrwxrwx 1 root root 34 Oct  3 10:32 default -> /etc/nginx/sites-available/default
harish@Nithin:~/Linux-Server-Administration$ sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        #
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #       deny all;
        #}
}


# Virtual Host configuration for example.com
#
# You can move that to a different file under sites-available/ and symlink that
# to sites-enabled/ to enable it.
#
#server {
#       listen 80;
#       listen [::]:80;
#
#       server_name example.com;
#
#       root /var/www/example.com;
#       index index.html;
#
#       location / {
#               try_files $uri $uri/ =404;
#       }
#}
harish@Nithin:~/Linux-Server-Administration$
harish@Nithin:~/Linux-Server-Administration$  sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        #
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #       deny all;
        #}
}


# Virtual Host configuration for example.com
#
# You can move that to a different file under sites-available/ and symlink that
# to sites-enabled/ to enable it.
#
#server {
#       listen 80;
#       listen [::]:80;
#
#       server_name example.com;
#
#       root /var/www/example.com;
#       index index.html;
#
#       location / {
#               try_files $uri $uri/ =404;
#       }
#}
harish@Nithin:~/Linux-Server-Administration$ sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        #
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #       deny all;
        #}
}


# Virtual Host configuration for example.com
#
# You can move that to a different file under sites-available/ and symlink that
# to sites-enabled/ to enable it.
#
#server {
#       listen 80;
#       listen [::]:80;
#
#       server_name example.com;
#
#       root /var/www/example.com;
#       index index.html;
#
#       location / {
#               try_files $uri $uri/ =404;
#       }
#}
harish@Nithin:~/Linux-Server-Administration$ sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        #
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #       deny all;
        #}
}


# Virtual Host configuration for example.com
#
# You can move that to a different file under sites-available/ and symlink that
# to sites-enabled/ to enable it.
#
#server {
#       listen 80;
#       listen [::]:80;
#
#       server_name example.com;
#
#       root /var/www/example.com;
#       index index.html;
#
#       location / {
#               try_files $uri $uri/ =404;
#       }
#}
harish@Nithin:~/Linux-Server-Administration$ sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        #
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #       deny all;
        #}
}


# Virtual Host configuration for example.com
#
# You can move that to a different file under sites-available/ and symlink that
# to sites-enabled/ to enable it.
#
#server {
#       listen 80;
#       listen [::]:80;
#
#       server_name example.com;
#
#       root /var/www/example.com;
#       index index.html;
#
#       location / {
#               try_files $uri $uri/ =404;
#       }
#}
harish@Nithin:~/Linux-Server-Administration$ sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        #
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #       deny all;
        #}
}


# Virtual Host configuration for example.com
#
# You can move that to a different file under sites-available/ and symlink that
# to sites-enabled/ to enable it.
#
#server {
#       listen 80;
#       listen [::]:80;
#
#       server_name example.com;
#
#       root /var/www/example.com;
#       index index.html;
#
#       location / {
#               try_files $uri $uri/ =404;
#       }
#}
harish@Nithin:~/Linux-Server-Administration$ sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        #
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #       deny all;
        #}
}


# Virtual Host configuration for example.com
#
# You can move that to a different file under sites-available/ and symlink that
# to sites-enabled/ to enable it.
#
#server {
#       listen 80;
#       listen [::]:80;
#
#       server_name example.com;
#
#       root /var/www/example.com;
#       index index.html;
#
#       location / {
#               try_files $uri $uri/ =404;
#       }
#}
harish@Nithin:~/Linux-Server-Administration$ sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        #
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #       deny all;
        #}
}


# Virtual Host configuration for example.com
#
# You can move that to a different file under sites-available/ and symlink that
# to sites-enabled/ to enable it.
#
#server {
#       listen 80;
#       listen [::]:80;
#
#       server_name example.com;
#
#       root /var/www/example.com;
#       index index.html;
#
#       location / {
#               try_files $uri $uri/ =404;
#       }
#}
harish@Nithin:~/Linux-Server-Administration$ sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
harish@Nithin:~/Linux-Server-Administration$  sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        #
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #       deny all;
        #}
}


# Virtual Host configuration for example.com
#
# You can move that to a different file under sites-available/ and symlink that
# to sites-enabled/ to enable it.
#
#server {
#       listen 80;
#       listen [::]:80;
#
#       server_name example.com;
#
#       root /var/www/example.com;
#       index index.html;
#
#       location / {
#               try_files $uri $uri/ =404;
#       }
#}
harish@Nithin:~/Linux-Server-Administration$ sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        #
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #       deny all;
        #}
}


# Virtual Host configuration for example.com
#
# You can move that to a different file under sites-available/ and symlink that
# to sites-enabled/ to enable it.
#
#server {
#       listen 80;
#       listen [::]:80;
#
#       server_name example.com;
#
#       root /var/www/example.com;
#       index index.html;
#
#       location / {
#               try_files $uri $uri/ =404;
#       }
#}
harish@Nithin:~/Linux-Server-Administration$ sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        #
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #       deny all;
        #}
}


# Virtual Host configuration for example.com
#
# You can move that to a different file under sites-available/ and symlink that
# to sites-enabled/ to enable it.
#
#server {
#       listen 80;
#       listen [::]:80;
#
#       server_name example.com;
#
#       root /var/www/example.com;
#       index index.html;
#
#       location / {
#               try_files $uri $uri/ =404;
#       }
#}
harish@Nithin:~/Linux-Server-Administration$ sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        #
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #       deny all;
        #}
}


# Virtual Host configuration for example.com
#
# You can move that to a different file under sites-available/ and symlink that
# to sites-enabled/ to enable it.
#
#server {
#       listen 80;
#       listen [::]:80;
#
#       server_name example.com;
#
#       root /var/www/example.com;
#       index index.html;
#
#       location / {
#               try_files $uri $uri/ =404;
#       }
#}
harish@Nithin:~/Linux-Server-Administration$ sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        #
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #       deny all;
        #}
}


# Virtual Host configuration for example.com
#
# You can move that to a different file under sites-available/ and symlink that
# to sites-enabled/ to enable it.
#
#server {
#       listen 80;
#       listen [::]:80;
#
#       server_name example.com;
#
#       root /var/www/example.com;
#       index index.html;
#
#       location / {
#               try_files $uri $uri/ =404;
#       }
#}
harish@Nithin:~/Linux-Server-Administration$ sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        #
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #       deny all;
        #}
}


# Virtual Host configuration for example.com
#
# You can move that to a different file under sites-available/ and symlink that
# to sites-enabled/ to enable it.
#
#server {
#       listen 80;
#       listen [::]:80;
#
#       server_name example.com;
#
#       root /var/www/example.com;
#       index index.html;
#
#       location / {
#               try_files $uri $uri/ =404;
#       }
#}
harish@Nithin:~/Linux-Server-Administration$ sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        #
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #       deny all;
        #}
}


# Virtual Host configuration for example.com
#
# You can move that to a different file under sites-available/ and symlink that
# to sites-enabled/ to enable it.
#
#server {
#       listen 80;
#       listen [::]:80;
#
#       server_name example.com;
#
#       root /var/www/example.com;
#       index index.html;
#
#       location / {
#               try_files $uri $uri/ =404;
#       }
#}
harish@Nithin:~/Linux-Server-Administration$ sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        #
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #       deny all;
        #}
}


# Virtual Host configuration for example.com
#
# You can move that to a different file under sites-available/ and symlink that
# to sites-enabled/ to enable it.
#
#server {
#       listen 80;
#       listen [::]:80;
#
#       server_name example.com;
#
#       root /var/www/example.com;
#       index index.html;
#
#       location / {
#               try_files $uri $uri/ =404;
#       }
#}
harish@Nithin:~/Linux-Server-Administration$
harish@Nithin:~/Linux-Server-Administration$  sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
harish@Nithin:~/Linux-Server-Administration$  sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        #
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #       deny all;
        #}
}


# Virtual Host configuration for example.com
#
# You can move that to a different file under sites-available/ and symlink that
# to sites-enabled/ to enable it.
#
#server {
#       listen 80;
#       listen [::]:80;
#
#       server_name example.com;
#
#       root /var/www/example.com;
#       index index.html;
#
#       location / {
#               try_files $uri $uri/ =404;
#       }
#}
harish@Nithin:~/Linux-Server-Administration$ sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        #
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #       deny all;
        #}
}


# Virtual Host configuration for example.com
#
# You can move that to a different file under sites-available/ and symlink that
# to sites-enabled/ to enable it.
#
#server {
#       listen 80;
#       listen [::]:80;
#
#       server_name example.com;
#
#       root /var/www/example.com;
#       index index.html;
#
#       location / {
#               try_files $uri $uri/ =404;
#       }
#}
harish@Nithin:~/Linux-Server-Administration$ sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        #
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #       deny all;
        #}
}


# Virtual Host configuration for example.com
#
# You can move that to a different file under sites-available/ and symlink that
# to sites-enabled/ to enable it.
#
#server {
#       listen 80;
#       listen [::]:80;
#
#       server_name example.com;
#
#       root /var/www/example.com;
#       index index.html;
#
#       location / {
#               try_files $uri $uri/ =404;
#       }
#}
harish@Nithin:~/Linux-Server-Administration$ sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        #
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #       deny all;
        #}
}


# Virtual Host configuration for example.com
#
# You can move that to a different file under sites-available/ and symlink that
# to sites-enabled/ to enable it.
#
#server {
#       listen 80;
#       listen [::]:80;
#
#       server_name example.com;
#
#       root /var/www/example.com;
#       index index.html;
#
#       location / {
#               try_files $uri $uri/ =404;
#       }
#}
harish@Nithin:~/Linux-Server-Administration$ sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        #
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #       deny all;
        #}
}


# Virtual Host configuration for example.com
#
# You can move that to a different file under sites-available/ and symlink that
# to sites-enabled/ to enable it.
#
#server {
#       listen 80;
#       listen [::]:80;
#
#       server_name example.com;
#
#       root /var/www/example.com;
#       index index.html;
#
#       location / {
#               try_files $uri $uri/ =404;
#       }
#}
harish@Nithin:~/Linux-Server-Administration$ sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        #
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #       deny all;
        #}
}


# Virtual Host configuration for example.com
#
# You can move that to a different file under sites-available/ and symlink that
# to sites-enabled/ to enable it.
#
#server {
#       listen 80;
#       listen [::]:80;
#
#       server_name example.com;
#
#       root /var/www/example.com;
#       index index.html;
#
#       location / {
#               try_files $uri $uri/ =404;
#       }
#}
harish@Nithin:~/Linux-Server-Administration$ sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        #
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #       deny all;
        #}
}


# Virtual Host configuration for example.com
#
# You can move that to a different file under sites-available/ and symlink that
# to sites-enabled/ to enable it.
#
#server {
#       listen 80;
#       listen [::]:80;
#
#       server_name example.com;
#
#       root /var/www/example.com;
#       index index.html;
#
#       location / {
#               try_files $uri $uri/ =404;
#       }
#}
harish@Nithin:~/Linux-Server-Administration$ sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        #
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #       deny all;
        #}
}


# Virtual Host configuration for example.com
#
# You can move that to a different file under sites-available/ and symlink that
# to sites-enabled/ to enable it.
#
#server {
#       listen 80;
#       listen [::]:80;
#
#       server_name example.com;
#
#       root /var/www/example.com;
#       index index.html;
#
#       location / {
#               try_files $uri $uri/ =404;
#       }
#}
harish@Nithin:~/Linux-Server-Administration$
harish@Nithin:~/Linux-Server-Administration$  sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
harish@Nithin:~/Linux-Server-Administration$  sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        #
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #       deny all;
        #}
}


# Virtual Host configuration for example.com
#
# You can move that to a different file under sites-available/ and symlink that
# to sites-enabled/ to enable it.
#
#server {
#       listen 80;
#       listen [::]:80;
#
#       server_name example.com;
#
#       root /var/www/example.com;
#       index index.html;
#
#       location / {
#               try_files $uri $uri/ =404;
#       }
#}
harish@Nithin:~/Linux-Server-Administration$ sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        #
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #       deny all;
        #}
}


# Virtual Host configuration for example.com
#
# You can move that to a different file under sites-available/ and symlink that
# to sites-enabled/ to enable it.
#
#server {
#       listen 80;
#       listen [::]:80;
#
#       server_name example.com;
#
#       root /var/www/example.com;
#       index index.html;
#
#       location / {
#               try_files $uri $uri/ =404;
#       }
#}
harish@Nithin:~/Linux-Server-Administration$ sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        #
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #       deny all;
        #}
}


# Virtual Host configuration for example.com
#
# You can move that to a different file under sites-available/ and symlink that
# to sites-enabled/ to enable it.
#
#server {
#       listen 80;
#       listen [::]:80;
#
#       server_name example.com;
#
#       root /var/www/example.com;
#       index index.html;
#
#       location / {
#               try_files $uri $uri/ =404;
#       }
#}
harish@Nithin:~/Linux-Server-Administration$ sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        #
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #       deny all;
        #}
}


# Virtual Host configuration for example.com
#
# You can move that to a different file under sites-available/ and symlink that
# to sites-enabled/ to enable it.
#
#server {
#       listen 80;
#       listen [::]:80;
#
#       server_name example.com;
#
#       root /var/www/example.com;
#       index index.html;
#
#       location / {
#               try_files $uri $uri/ =404;
#       }
#}
harish@Nithin:~/Linux-Server-Administration$ sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        #
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #       deny all;
        #}
}


# Virtual Host configuration for example.com
#
# You can move that to a different file under sites-available/ and symlink that
# to sites-enabled/ to enable it.
#
#server {
#       listen 80;
#       listen [::]:80;
#
#       server_name example.com;
#
#       root /var/www/example.com;
#       index index.html;
#
#       location / {
#               try_files $uri $uri/ =404;
#       }
#}
harish@Nithin:~/Linux-Server-Administration$ sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        #
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #       deny all;
        #}
}


# Virtual Host configuration for example.com
#
# You can move that to a different file under sites-available/ and symlink that
# to sites-enabled/ to enable it.
#
#server {
#       listen 80;
#       listen [::]:80;
#
#       server_name example.com;
#
#       root /var/www/example.com;
#       index index.html;
#
#       location / {
#               try_files $uri $uri/ =404;
#       }
#}
harish@Nithin:~/Linux-Server-Administration$ sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        #
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #       deny all;
        #}
}


# Virtual Host configuration for example.com
#
# You can move that to a different file under sites-available/ and symlink that
# to sites-enabled/ to enable it.
#
#server {
#       listen 80;
#       listen [::]:80;
#
#       server_name example.com;
#
#       root /var/www/example.com;
#       index index.html;
#
#       location / {
#               try_files $uri $uri/ =404;
#       }
#}
harish@Nithin:~/Linux-Server-Administration$ sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        #
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #       deny all;
        #}
}


# Virtual Host configuration for example.com
#
# You can move that to a different file under sites-available/ and symlink that
# to sites-enabled/ to enable it.
#
#server {
#       listen 80;
#       listen [::]:80;
#
#       server_name example.com;
#
#       root /var/www/example.com;
#       index index.html;
#
#       location / {
#               try_files $uri $uri/ =404;
#       }
#}
harish@Nithin:~/Linux-Server-Administration$
harish@Nithin:~/Linux-Server-Administration$  sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
harish@Nithin:~/Linux-Server-Administration$  sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        #
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #       deny all;
        #}
}


# Virtual Host configuration for example.com
#
# You can move that to a different file under sites-available/ and symlink that
# to sites-enabled/ to enable it.
#
#server {
#       listen 80;
#       listen [::]:80;
#
#       server_name example.com;
#
#       root /var/www/example.com;
#       index index.html;
#
#       location / {
#               try_files $uri $uri/ =404;
#       }
#}
harish@Nithin:~/Linux-Server-Administration$ sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        #
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #       deny all;
        #}
}


# Virtual Host configuration for example.com
#
# You can move that to a different file under sites-available/ and symlink that
# to sites-enabled/ to enable it.
#
#server {
#       listen 80;
#       listen [::]:80;
#
#       server_name example.com;
#
#       root /var/www/example.com;
#       index index.html;
#
#       location / {
#               try_files $uri $uri/ =404;
#       }
#}
harish@Nithin:~/Linux-Server-Administration$ sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        #
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #       deny all;
        #}
}


# Virtual Host configuration for example.com
#
# You can move that to a different file under sites-available/ and symlink that
# to sites-enabled/ to enable it.
#
#server {
#       listen 80;
#       listen [::]:80;
#
#       server_name example.com;
#
#       root /var/www/example.com;
#       index index.html;
#
#       location / {
#               try_files $uri $uri/ =404;
#       }
#}
harish@Nithin:~/Linux-Server-Administration$ sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        #
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #       deny all;
        #}
}


# Virtual Host configuration for example.com
#
# You can move that to a different file under sites-available/ and symlink that
# to sites-enabled/ to enable it.
#
#server {
#       listen 80;
#       listen [::]:80;
#
#       server_name example.com;
#
#       root /var/www/example.com;
#       index index.html;
#
#       location / {
#               try_files $uri $uri/ =404;
#       }
#}
harish@Nithin:~/Linux-Server-Administration$ sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        #
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #       deny all;
        #}
}


# Virtual Host configuration for example.com
#
# You can move that to a different file under sites-available/ and symlink that
# to sites-enabled/ to enable it.
#
#server {
#       listen 80;
#       listen [::]:80;
#
#       server_name example.com;
#
#       root /var/www/example.com;
#       index index.html;
#
#       location / {
#               try_files $uri $uri/ =404;
#       }
#}
harish@Nithin:~/Linux-Server-Administration$ sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        #
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #       deny all;
        #}
}


# Virtual Host configuration for example.com
#
# You can move that to a different file under sites-available/ and symlink that
# to sites-enabled/ to enable it.
#
#server {
#       listen 80;
#       listen [::]:80;
#
#       server_name example.com;
#
#       root /var/www/example.com;
#       index index.html;
#
#       location / {
#               try_files $uri $uri/ =404;
#       }
#}
harish@Nithin:~/Linux-Server-Administration$ sudo cat /etc/nginx/sites-available/default
##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # SSL configuration
        #
        # listen 443 ssl default_server;
        # listen [::]:443 ssl default_server;
        #
        # Note: You should disable gzip for SSL traffic.
        # See: https://bugs.debian.org/773332
        #
        # Read up on ssl_ciphers to ensure a secure configuration.
        # See: https://bugs.debian.org/765782
        #
        # Self signed certs generated by the ssl-cert package
        # Don't use them in a production server!
        #
        # include snippets/snakeoil.conf;

        root /var/www/html;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        #
        #location ~ \.php$ {
        #       include snippets/fastcgi-php.conf;
        #
        #       # With php-fpm (or other unix sockets):
        #       fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        #       # With php-cgi (or other tcp sockets):
        #       fastcgi_pass 127.0.0.1:9000;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #

     harish@Nithin:~/Linux-Server-Administration$ sudo mkdir -p /var/www/linux-practice
[sudo: authenticate] Password:
harish@Nithin:~/Linux-Server-Administration$ sudo nano /var/www/linux-practice/index.html
harish@Nithin:~/Linux-Server-Administration$ ls -l /var/www/linux-practice/
total 4
-rw-r--r-- 1 root root 251 Dec 13 14:11 index.html
harish@Nithin:~/Linux-Server-Administration$ sudo ss -ltnp 'sport = :8080'
State  Recv-Q  Send-Q    Local Address:Port     Peer Address:Port  Process
harish@Nithin:~/Linux-Server-Administration$ curl -i http://localhost:8080
curl: (7) Failed to connect to localhost port 8080 after 0 ms: Could not connect to server
harish@Nithin:~/Linux-Server-Administration$ sudo nginx -T | grep -n -E '8080|auth_basic'
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
harish@Nithin:~/Linux-Server-Administration$ ls -l /var/www/linux-practice/
total 4
-rw-r--r-- 1 root root 251 Dec 13 14:11 index.html
harish@Nithin:~/Linux-Server-Administration$ sudo nano /etc/nginx/sites-available/linux-practice
harish@Nithin:~/Linux-Server-Administration$ ls -l /var/www/linux-practice/
total 4
-rw-r--r-- 1 root root 251 Dec 13 14:11 index.html
harish@Nithin:~/Linux-Server-Administration$ ls -l /var/www/linux-practice/
total 4
-rw-r--r-- 1 root root 251 Dec 13 14:11 index.html
harish@Nithin:~/Linux-Server-Administration$ ls -l /etc/nginx/sites-available/linux-practice
-rw-r--r-- 1 root root 194 Dec 13 14:13 /etc/nginx/sites-available/linux-practice
harish@Nithin:~/Linux-Server-Administration$ sudo ln -s /etc/nginx/sites-available/linux-practice /etc/nginx/sites-enabled/
harish@Nithin:~/Linux-Server-Administration$ sudo nginx -t
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
harish@Nithin:~/Linux-Server-Administration$ sudo nginx -s reload
2026/12/13 14:15:06 [notice] 19902#19902: signal process started
harish@Nithin:~/Linux-Server-Administration$ sudo ss -ltnp 'sport = :8082'
State    Recv-Q   Send-Q       Local Address:Port       Peer Address:Port   Process
LISTEN   0        511                0.0.0.0:8082            0.0.0.0:*       users:(("nginx",pid=19915,fd=33),("nginx",pid=19914,fd=33),("nginx",pid=19913,fd=33),("nginx",pid=19912,fd=33),("nginx",pid=19911,fd=33),("nginx",pid=19910,fd=33),("nginx",pid=19909,fd=33),("nginx",pid=19908,fd=33),("nginx",pid=19907,fd=33),("nginx",pid=19906,fd=33),("nginx",pid=19905,fd=33),("nginx",pid=19904,fd=33),("nginx",pid=11223,fd=33))
LISTEN   0        511                   [::]:8082               [::]:*       users:(("nginx",pid=19915,fd=34),("nginx",pid=19914,fd=34),("nginx",pid=19913,fd=34),("nginx",pid=19912,fd=34),("nginx",pid=19911,fd=34),("nginx",pid=19910,fd=34),("nginx",pid=19909,fd=34),("nginx",pid=19908,fd=34),("nginx",pid=19907,fd=34),("nginx",pid=19906,fd=34),("nginx",pid=19905,fd=34),("nginx",pid=19904,fd=34),("nginx",pid=11223,fd=34))
harish@Nithin:~/Linux-Server-Administration$ curl -i http://localhost:8082
HTTP/1.1 200 OK
Server: nginx/1.28.3 (Ubuntu)
Date: Sun, 13 Dec 2026 14:15:30 GMT
Content-Type: text/html
Content-Length: 251
Last-Modified: Sun, 13 Dec 2026 14:11:26 GMT
Connection: keep-alive
ETag: "6b1ea78e-fb"
Accept-Ranges: bytes

<!DOCTYPE html>
<html>
<head>
    <title>Linux Practice Website</title>
</head>
<body>
    <h1>Welcome to My Second Website</h1>
    <h2>Hosted Using Nginx</h2>
    <p>This website is running on Ubuntu Linux.</p>
    <p>Port: 8080</p>
</body>
</html>
harish@Nithin:~/Linux-Server-Administration$ sudo ss -ltnp | grep nginx
LISTEN 0      511           0.0.0.0:8082      0.0.0.0:*    users:(("nginx",pid=19915,fd=33),("nginx",pid=19914,fd=33),("nginx",pid=19913,fd=33),("nginx",pid=19912,fd=33),("nginx",pid=19911,fd=33),("nginx",pid=19910,fd=33),("nginx",pid=19909,fd=33),("nginx",pid=19908,fd=33),("nginx",pid=19907,fd=33),("nginx",pid=19906,fd=33),("nginx",pid=19905,fd=33),("nginx",pid=19904,fd=33),("nginx",pid=11223,fd=33))
LISTEN 0      511           0.0.0.0:80        0.0.0.0:*    users:(("nginx",pid=19915,fd=5),("nginx",pid=19914,fd=5),("nginx",pid=19913,fd=5),("nginx",pid=19912,fd=5),("nginx",pid=19911,fd=5),("nginx",pid=19910,fd=5),("nginx",pid=19909,fd=5),("nginx",pid=19908,fd=5),("nginx",pid=19907,fd=5),("nginx",pid=19906,fd=5),("nginx",pid=19905,fd=5),("nginx",pid=19904,fd=5),("nginx",pid=11223,fd=5))
LISTEN 0      511              [::]:8082         [::]:*    users:(("nginx",pid=19915,fd=34),("nginx",pid=19914,fd=34),("nginx",pid=19913,fd=34),("nginx",pid=19912,fd=34),("nginx",pid=19911,fd=34),("nginx",pid=19910,fd=34),("nginx",pid=19909,fd=34),("nginx",pid=19908,fd=34),("nginx",pid=19907,fd=34),("nginx",pid=19906,fd=34),("nginx",pid=19905,fd=34),("nginx",pid=19904,fd=34),("nginx",pid=11223,fd=34))
LISTEN 0      511              [::]:80           [::]:*    users:(("nginx",pid=19915,fd=6),("nginx",pid=19914,fd=6),("nginx",pid=19913,fd=6),("nginx",pid=19912,fd=6),("nginx",pid=19911,fd=6),("nginx",pid=19910,fd=6),("nginx",pid=19909,fd=6),("nginx",pid=19908,fd=6),("nginx",pid=19907,fd=6),("nginx",pid=19906,fd=6),("nginx",pid=19905,fd=6),("nginx",pid=19904,fd=6),("nginx",pid=11223,fd=6))
harish@Nithin:~/Linux-Server-Administration$ curl -I http://localhost:8080
curl: (7) Failed to connect to localhost port 8080 after 0 ms: Could not connect to server
harish@Nithin:~/Linux-Server-Administration$ curl -I http://localhost:8082
HTTP/1.1 200 OK
Server: nginx/1.28.3 (Ubuntu)
Date: Sun, 13 Dec 2026 14:16:31 GMT
Content-Type: text/html
Content-Length: 251
Last-Modified: Sun, 13 Dec 2026 14:11:26 GMT
Connection: keep-alive
ETag: "6b1ea78e-fb"
Accept-Ranges: bytes

harish@Nithin:~/Linux-Server-Administration$ curl -I http://localhost:80
HTTP/1.1 200 OK
Server: nginx/1.28.3 (Ubuntu)
Date: Sun, 13 Dec 2026 14:16:40 GMT
Content-Type: text/html
Content-Length: 880
Last-Modified: Sun, 13 Dec 2026 14:01:44 GMT
Connection: keep-alive
ETag: "6b1ea548-370"
Accept-Ranges: bytes

harish@Nithin:~/Linux-Server-Administration$
harish@Nithin:~/Linux-Server-Administration$
# PHASE 6 - LINUX PROCESS MANAGEMENT

# 1. View processes
echo "===== PROCESS LIST ====="
ps
ps -ef | head -20
ps aux | head -20
ps -ef | grep '[n]ginx'

# 2. Process monitoring
echo "===== CPU AND MEMORY ====="
free -h
uptime
nproc
lscpu | head -15

# 3. Process IDs
echo "===== PROCESS IDS ====="
pgrep -a nginx
pidof nginx

# 4. Background process management
echo "===== BACKGROUND PROCESS ====="
sleep 300 &
SLEEP_PID=$!
echo "Sleep Process PID: $SLEEP_PID"
jobs
ps -p "$SLEEP_PID" -o pid,ppid,stat,cmd

# 5. Terminate test process gracefully
echo "===== TERMINATING TEST PROCESS ====="
kill -TERM "$SLEEP_PID"
sleep 1
ps -p "$SLEEP_PID" -o pid,stat,cmd

# 6. Nginx process inspection
echo "===== NGINX PROCESSES ====="
pgrep -a nginx
ps -ef | grep '[n]ginx'

# 7. Network listening ports
echo "===== NGINX LISTENING PORTS ====="
sudo ss -ltnp | grep nginx

# 8. Nginx service status
echo "===== NGINX SERVICE STATUS ====="
sudo service nginx status

# 9. Nginx configuration test
echo "===== NGINX CONFIGURATION TEST ====="
sudo nginx -t

# 10. Reload Nginx
echo "===== RELOADING NGINX ====="
sudo service nginx reload

# 11. Final verification
echo "===== FINAL WEBSITE TESTS ====="
curl -I http://localhost
curl -I http://localhost:8082

echo "===== PHASE 6 COMMANDS COMPLETED ====="
===== PROCESS LIST =====
    PID TTY          TIME CMD
  19744 pts/4    00:00:00 bash
  20004 pts/4    00:00:00 ps
UID          PID    PPID  C STIME TTY          TIME CMD
root           1       0  0 10:46 ?        00:00:05 /usr/lib/systemd/systemd --system --deserialize=8
root           2       1  0 10:46 hvc0     00:00:00 /init
root           7       2  0 10:46 hvc0     00:00:00 plan9 --control-socket 7 --log-level 4 --server-fd 8 --pipe-fd 10 --log-truncate
root         161       1  0 10:46 ?        00:00:00 snapfuse /var/lib/snapd/snaps/core26_646.snap /snap/core26/646 -o ro,nodev,allow_other,suid
root         162       1  0 10:46 ?        00:00:00 snapfuse /var/lib/snapd/snaps/htop_6487.snap /snap/htop/6487 -o ro,nodev,allow_other,suid
root         163       1  0 10:46 ?        00:00:00 snapfuse /var/lib/snapd/snaps/core24_1643.snap /snap/core24/1643 -o ro,nodev,allow_other,suid
root         171       1  0 10:46 ?        00:00:00 snapfuse /var/lib/snapd/snaps/htop_6664.snap /snap/htop/6664 -o ro,nodev,allow_other,suid
root         174       1  0 10:46 ?        00:00:02 snapfuse /var/lib/snapd/snaps/snapd_27710.snap /snap/snapd/27710 -o ro,nodev,allow_other,suid
root         205       1  0 10:46 ?        00:00:00 /bin/sh /usr/lib/systemd/scripts/chronyd-starter.sh -n -F 1
root         206       1  0 10:46 ?        00:00:00 /usr/sbin/cron -f -P
message+     207       1  0 10:46 ?        00:00:00 @dbus-daemon --system --address=systemd: --nofork --nopidfile --systemd-activation --syslog-only
root         213       1  0 10:46 ?        00:00:00 /usr/bin/python3 /usr/bin/networkd-dispatcher --run-startup-triggers
root         222       1  0 10:46 ?        00:00:00 /usr/lib/systemd/systemd-logind
root         252       1  0 10:46 tty1     00:00:00 /usr/sbin/agetty --noreset --noclear --issue-file=/etc/issue:/etc/issue.d:/run/issue.d:/usr/lib/issue.d - linux
root         286       1  0 10:46 ?        00:00:00 /usr/bin/python3 /usr/share/unattended-upgrades/unattended-upgrade-shutdown --wait-for-signal
_chrony      307     205  0 10:46 ?        00:00:00 /usr/sbin/chronyd -n -F 1 -x
_chrony      314     307  0 10:46 ?        00:00:00 /usr/sbin/chronyd -n -F 1 -x
root         433       2  0 10:46 ?        00:00:00 login -- harish
harish       476       1  0 10:46 ?        00:00:00 /usr/lib/systemd/systemd --user --deserialize=8
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root           1  0.0  0.1  24888 13848 ?        Ss   10:46   0:05 /usr/lib/systemd/systemd --system --deserialize=8
root           2  0.0  0.0   3180  2208 hvc0     Sl+  10:46   0:00 /init
root           7  0.0  0.0   3180  2040 hvc0     Sl+  10:46   0:00 plan9 --control-socket 7 --log-level 4 --server-fd 8 --pipe-fd 10 --log-truncate
root         161  0.0  0.0 232948  6092 ?        Ssl  10:46   0:00 snapfuse /var/lib/snapd/snaps/core26_646.snap /snap/core26/646 -o ro,nodev,allow_other,suid
root         162  0.0  0.0 159216  1628 ?        Ssl  10:46   0:00 snapfuse /var/lib/snapd/snaps/htop_6487.snap /snap/htop/6487 -o ro,nodev,allow_other,suid
root         163  0.0  0.0 159348  1848 ?        Ssl  10:46   0:00 snapfuse /var/lib/snapd/snaps/core24_1643.snap /snap/core24/1643 -o ro,nodev,allow_other,suid
root         171  0.0  0.0 233740  3236 ?        Ssl  10:46   0:00 snapfuse /var/lib/snapd/snaps/htop_6664.snap /snap/htop/6664 -o ro,nodev,allow_other,suid
root         174  0.0  0.1 380412 11780 ?        Ssl  10:46   0:02 snapfuse /var/lib/snapd/snaps/snapd_27710.snap /snap/snapd/27710 -o ro,nodev,allow_other,suid
root         205  0.0  0.0   2888  1948 ?        Ss   10:46   0:00 /bin/sh /usr/lib/systemd/scripts/chronyd-starter.sh -n -F 1
root         206  0.0  0.0   4472  3172 ?        Ss   10:46   0:00 /usr/sbin/cron -f -P
message+     207  0.0  0.0   9128  5840 ?        Ss   10:46   0:00 @dbus-daemon --system --address=systemd: --nofork --nopidfile --systemd-activation --syslog-only
root         213  0.0  0.3  44092 29724 ?        Ss   10:46   0:00 /usr/bin/python3 /usr/bin/networkd-dispatcher --run-startup-triggers
root         222  0.0  0.1  18584  9616 ?        Ss   10:46   0:00 /usr/lib/systemd/systemd-logind
root         252  0.0  0.0   5492  2740 tty1     Ss+  10:46   0:00 /usr/sbin/agetty --noreset --noclear --issue-file=/etc/issue:/etc/issue.d:/run/issue.d:/usr/lib/issue.d - linux
root         286  0.0  0.4 123456 32604 ?        Ssl  10:46   0:00 /usr/bin/python3 /usr/share/unattended-upgrades/unattended-upgrade-shutdown --wait-for-signal
_chrony      307  0.0  0.0  20420  7916 ?        S    10:46   0:00 /usr/sbin/chronyd -n -F 1 -x
_chrony      314  0.0  0.0  12092  2464 ?        S    10:46   0:00 /usr/sbin/chronyd -n -F 1 -x
root         433  0.0  0.0   8648  5660 ?        Ss   10:46   0:00 login -- harish
harish       476  0.0  0.1  22584 10760 ?        Ss   10:46   0:00 /usr/lib/systemd/systemd --user --deserialize=8
root       11223       1  0 13:25 ?        00:00:00 nginx: master process /usr/sbin/nginx -g daemon on; master_process on;
www-data   19904   11223  0 14:15 ?        00:00:00 nginx: worker process
www-data   19905   11223  0 14:15 ?        00:00:00 nginx: worker process
www-data   19906   11223  0 14:15 ?        00:00:00 nginx: worker process
www-data   19907   11223  0 14:15 ?        00:00:00 nginx: worker process
www-data   19908   11223  0 14:15 ?        00:00:00 nginx: worker process
www-data   19909   11223  0 14:15 ?        00:00:00 nginx: worker process
www-data   19910   11223  0 14:15 ?        00:00:00 nginx: worker process
www-data   19911   11223  0 14:15 ?        00:00:00 nginx: worker process
www-data   19912   11223  0 14:15 ?        00:00:00 nginx: worker process
www-data   19913   11223  0 14:15 ?        00:00:00 nginx: worker process
www-data   19914   11223  0 14:15 ?        00:00:00 nginx: worker process
www-data   19915   11223  0 14:15 ?        00:00:00 nginx: worker process
===== CPU AND MEMORY =====
               total        used        free      shared  buff/cache   available
Mem:           7.6Gi       650Mi       6.4Gi       3.9Mi       714Mi       7.0Gi
Swap:          2.0Gi          0B       2.0Gi
 14:20:32 up  3:34,  2 users,  load average: 0.00, 0.01, 0.00
12
Architecture:                            x86_64
CPU op-mode(s):                          32-bit, 64-bit
Address sizes:                           39 bits physical, 48 bits virtual
Byte Order:                              Little Endian
CPU(s):                                  12
On-line CPU(s) list:                     0-11
Vendor ID:                               GenuineIntel
Model name:                              Intel(R) Core(TM) 5 120U
CPU family:                              6
Model:                                   186
Thread(s) per core:                      2
Core(s) per socket:                      6
Socket(s):                               1
Stepping:                                3
BogoMIPS:                                4992.00
===== PROCESS IDS =====
11223 nginx: master process /usr/sbin/nginx -g daemon on; master_process on;
19904 nginx: worker process
19905 nginx: worker process
19906 nginx: worker process
19907 nginx: worker process
19908 nginx: worker process
19909 nginx: worker process
19910 nginx: worker process
19911 nginx: worker process
19912 nginx: worker process
19913 nginx: worker process
19914 nginx: worker process
19915 nginx: worker process
19915 19914 19913 19912 19911 19910 19909 19908 19907 19906 19905 19904 11223
===== BACKGROUND PROCESS =====
[1] 20044
Sleep Process PID: 20044
[1]+  Running                    sleep 300 &
    PID    PPID STAT CMD
  20044   19744 S    sleep 300
===== TERMINATING TEST PROCESS =====
[1]+  Terminated                 sleep 300
    PID STAT CMD
===== NGINX PROCESSES =====
11223 nginx: master process /usr/sbin/nginx -g daemon on; master_process on;
19904 nginx: worker process
19905 nginx: worker process
19906 nginx: worker process
19907 nginx: worker process
19908 nginx: worker process
19909 nginx: worker process
19910 nginx: worker process
19911 nginx: worker process
19912 nginx: worker process
19913 nginx: worker process
19914 nginx: worker process
19915 nginx: worker process
root       11223       1  0 13:25 ?        00:00:00 nginx: master process /usr/sbin/nginx -g daemon on; master_process on;
www-data   19904   11223  0 14:15 ?        00:00:00 nginx: worker process
www-data   19905   11223  0 14:15 ?        00:00:00 nginx: worker process
www-data   19906   11223  0 14:15 ?        00:00:00 nginx: worker process
www-data   19907   11223  0 14:15 ?        00:00:00 nginx: worker process
www-data   19908   11223  0 14:15 ?        00:00:00 nginx: worker process
www-data   19909   11223  0 14:15 ?        00:00:00 nginx: worker process
www-data   19910   11223  0 14:15 ?        00:00:00 nginx: worker process
www-data   19911   11223  0 14:15 ?        00:00:00 nginx: worker process
www-data   19912   11223  0 14:15 ?        00:00:00 nginx: worker process
www-data   19913   11223  0 14:15 ?        00:00:00 nginx: worker process
www-data   19914   11223  0 14:15 ?        00:00:00 nginx: worker process
www-data   19915   11223  0 14:15 ?        00:00:00 nginx: worker process
===== NGINX LISTENING PORTS =====
LISTEN 0      511           0.0.0.0:8082      0.0.0.0:*    users:(("nginx",pid=19915,fd=33),("nginx",pid=19914,fd=33),("nginx",pid=19913,fd=33),("nginx",pid=19912,fd=33),("nginx",pid=19911,fd=33),("nginx",pid=19910,fd=33),("nginx",pid=19909,fd=33),("nginx",pid=19908,fd=33),("nginx",pid=19907,fd=33),("nginx",pid=19906,fd=33),("nginx",pid=19905,fd=33),("nginx",pid=19904,fd=33),("nginx",pid=11223,fd=33))
LISTEN 0      511           0.0.0.0:80        0.0.0.0:*    users:(("nginx",pid=19915,fd=5),("nginx",pid=19914,fd=5),("nginx",pid=19913,fd=5),("nginx",pid=19912,fd=5),("nginx",pid=19911,fd=5),("nginx",pid=19910,fd=5),("nginx",pid=19909,fd=5),("nginx",pid=19908,fd=5),("nginx",pid=19907,fd=5),("nginx",pid=19906,fd=5),("nginx",pid=19905,fd=5),("nginx",pid=19904,fd=5),("nginx",pid=11223,fd=5))
LISTEN 0      511              [::]:8082         [::]:*    users:(("nginx",pid=19915,fd=34),("nginx",pid=19914,fd=34),("nginx",pid=19913,fd=34),("nginx",pid=19912,fd=34),("nginx",pid=19911,fd=34),("nginx",pid=19910,fd=34),("nginx",pid=19909,fd=34),("nginx",pid=19908,fd=34),("nginx",pid=19907,fd=34),("nginx",pid=19906,fd=34),("nginx",pid=19905,fd=34),("nginx",pid=19904,fd=34),("nginx",pid=11223,fd=34))
LISTEN 0      511              [::]:80           [::]:*    users:(("nginx",pid=19915,fd=6),("nginx",pid=19914,fd=6),("nginx",pid=19913,fd=6),("nginx",pid=19912,fd=6),("nginx",pid=19911,fd=6),("nginx",pid=19910,fd=6),("nginx",pid=19909,fd=6),("nginx",pid=19908,fd=6),("nginx",pid=19907,fd=6),("nginx",pid=19906,fd=6),("nginx",pid=19905,fd=6),("nginx",pid=19904,fd=6),("nginx",pid=11223,fd=6))
===== NGINX SERVICE STATUS =====
● nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled; preset>
     Active: active (running) since Sun 2026-12-13 13:25:18 UTC; 55min ago
 Invocation: dd9a78d0d8434c098c24c93885c0df7c
       Docs: man:nginx(8)
   Main PID: 11223 (nginx)
      Tasks: 13 (limit: 9326)
     Memory: 11.9M (peak: 24.2M)
        CPU: 271ms
     CGroup: /system.slice/nginx.service
             ├─11223 "nginx: master process /usr/sbin/nginx -g daemon on; m>
             ├─19904 "nginx: worker process"
             ├─19905 "nginx: worker process"
             ├─19906 "nginx: worker process"
             ├─19907 "nginx: worker process"
             ├─19908 "nginx: worker process"
             ├─19909 "nginx: worker process"
             ├─19910 "nginx: worker process"
             ├─19911 "nginx: worker process"
             ├─19912 "nginx: worker process"
             ├─19913 "nginx: worker process"
             ├─19914 "nginx: worker process"
             └─19915 "nginx: worker process"

Dec 13 13:25:18 Nithin systemd[1]: Starting nginx.service - A high performa>
Dec 13 13:25:18 Nithin systemd[1]: Started nginx.service - A high performan>
lines 1-26/26 (END)
[1]+  Stopped                    sudo service nginx status
===== NGINX CONFIGURATION TEST =====
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
===== RELOADING NGINX =====
===== FINAL WEBSITE TESTS =====
HTTP/1.1 200 OK
Server: nginx/1.28.3 (Ubuntu)
Date: Sun, 13 Dec 2026 14:21:04 GMT
Content-Type: text/html
Content-Length: 880
Last-Modified: Sun, 13 Dec 2026 14:01:44 GMT
Connection: keep-alive
ETag: "6b1ea548-370"
Accept-Ranges: bytes

HTTP/1.1 200 OK
Server: nginx/1.28.3 (Ubuntu)
Date: Sun, 13 Dec 2026 14:21:04 GMT
Content-Type: text/html
Content-Length: 251
Last-Modified: Sun, 13 Dec 2026 14:11:26 GMT
Connection: keep-alive
ETag: "6b1ea78e-fb"
Accept-Ranges: bytes

===== PHASE 6 COMMANDS COMPLETED =====
harish@Nithin:~/Linux-Server-Administration$ htop
harish@Nithin:~/Linux-Server-Administration$
harish@Nithin:~/Linux-Server-Administration$
#!/bin/bash

# ==========================================
# PHASE 7: DISK MANAGEMENT AND COMPRESSION
# ==========================================

cd ~/Linux-Server-Administration || exit 1

# 1. Check disk space
echo "===== DISK SPACE ====="
df -h
df -Th

# 2. Check directory sizes
echo "===== DIRECTORY SIZES ====="
du -sh ~
du -sh ~/Linux-Server-Administration
du -h --max-depth=1 ~/Linux-Server-Administration

# 3. Check mounted filesystems
echo "===== MOUNTED FILESYSTEMS ====="
findmnt
lsblk

# 4. Check inode usage
echo "===== INODE USAGE ====="
df -i

# 5. Create storage practice directory
echo "===== CREATE STORAGE DIRECTORY ====="
mkdir -p storage-practice/source
mkdir -p storage-practice/archive
mkdir -p storage-practice/extracted

# 6. Create sample files
echo "===== CREATE SAMPLE FILES ====="
echo "Linux Disk Management Practice" > storage-practice/source/file1.txt
echo "Linux File Compression Practice" > storage-practice/source/file2.txt
echo "Linux System Administration Project" > storage-practice/source/file3.txt

# 7. Create a larger test file (10 MB)
echo "===== CREATE TEST FILE ====="
dd if=/dev/zero of=storage-practice/source/testfile.bin bs=1M count=10 status=progress

# 8. View file sizes
echo "===== FILE SIZES ====="
ls -lh storage-practice/source/
du -sh storage-practice/source/

# 9. Compress using gzip
echo "===== GZIP COMPRESSION ====="
gzip -k storage-practice/source/file1.txt
ls -lh storage-practice/source/

# 10. Compress using zip
echo "===== ZIP COMPRESSION ====="
zip -r storage-practice/archive/files.zip storage-practice/source/

# 11. Create tar archive
echo "===== TAR ARCHIVE ====="
tar -cvf storage-practice/archive/files.tar storage-practice/source/

# 12. Create compressed tar archive
echo "===== TAR GZIP ARCHIVE ====="
tar -czvf storage-practice/archive/files.tar.gz storage-practice/source/

# 13. List archive contents
echo "===== ARCHIVE CONTENTS ====="
unzip -l storage-practice/archive/files.zip
tar -tvf storage-practice/archive/files.tar
tar -tzvf storage-practice/archive/files.tar.gz

# 14. Extract ZIP archive
echo "===== EXTRACT ZIP ====="
unzip -o storage-practice/archive/files.zip -d storage-practice/extracted/

# 15. Extract TAR archive
echo "===== EXTRACT TAR ====="
mkdir -p storage-practice/extracted/tar
tar -xvf storage-practice/archive/files.tar -C storage-practice/extracted/tar/

# 16. Extract TAR.GZ archive
echo "===== EXTRACT TAR.GZ ====="
mkdir -p storage-practice/extracted/tar-gz
tar -xzvf storage-practice/archive/files.tar.gz -C storage-practice/extracted/tar-gz/

# 17. Verify extracted files
echo "===== VERIFY EXTRACTED FILES ====="
find storage-practice/extracted -type f -ls

# 18. Compare archive sizes
echo "===== ARCHIVE SIZES ====="
ls -lh storage-practice/archive/

# 19. Find large files
echo "===== FIND LARGE FILES ====="
find ~/Linux-Server-Administration -type f -size +1M -ls

# 20. Check final storage usage
echo "===== FINAL STORAGE REPORT ====="
du -sh storage-practice
df -h .

# 21. Save Phase 7 report
cat > reports/phase-7-disk-management.txt <<'EOF'
PHASE 7 - DISK MANAGEMENT AND COMPRESSION

Topics Practiced:
1. Disk space monitoring using df
2. Directory size monitoring using du
3. Mounted filesystem inspection using findmnt
4. Block device inspection using lsblk
5. Inode monitoring using df -i
6. File creation using dd
7. GZIP compression
8. ZIP compression and extraction
9. TAR archiving
10. TAR.GZ compression and extraction
11. Large file identification using find

Project: Linux Server Administration
EOF

echo "===== PHASE 7 COMMANDS COMPLETED ====="
===== DISK SPACE =====
Filesystem      Size  Used Avail Use% Mounted on
none            3.9G     0  3.9G   0% /usr/lib/modules/6.18.33.2-microsoft-standard-WSL2
none            3.9G  4.0K  3.9G   1% /mnt/wsl
drivers         428G  187G  241G  44% /usr/lib/wsl/drivers
/dev/sdd       1007G  2.7G  953G   1% /
none            3.9G   60K  3.9G   1% /mnt/wslg
none            3.9G     0  3.9G   0% /usr/lib/wsl/lib
rootfs          3.8G  2.8M  3.8G   1% /init
none            3.9G  868K  3.8G   1% /run
none            3.9G     0  3.9G   0% /run/lock
none            3.9G     0  3.9G   0% /run/shm
none            3.9G   80K  3.9G   1% /mnt/wslg/versions.txt
none            3.9G   80K  3.9G   1% /mnt/wslg/doc
C:\             428G  187G  241G  44% /mnt/c
D:\              30G  321M   30G   2% /mnt/d
tmpfs           3.9G     0  3.9G   0% /tmp
snapfuse         61M   61M     0 100% /snap/core26/646
snapfuse         11M   11M     0 100% /snap/htop/6487
snapfuse         67M   67M     0 100% /snap/core24/1643
snapfuse        4.7M  4.7M     0 100% /snap/htop/6664
snapfuse         51M   51M     0 100% /snap/snapd/27710
none            1.0M     0  1.0M   0% /run/credentials/getty@tty1.service
tmpfs           779M   12K  779M   1% /run/user/1000
tmpfs           779M   12K  779M   1% /run/user/0
none            1.0M     0  1.0M   0% /run/credentials/systemd-journald.service
none            1.0M     0  1.0M   0% /run/credentials/systemd-resolved.service
Filesystem     Type           Size  Used Avail Use% Mounted on
none           overlay        3.9G     0  3.9G   0% /usr/lib/modules/6.18.33.2-microsoft-standard-WSL2
none           tmpfs          3.9G  4.0K  3.9G   1% /mnt/wsl
drivers        9p             428G  187G  241G  44% /usr/lib/wsl/drivers
/dev/sdd       ext4          1007G  2.7G  953G   1% /
none           tmpfs          3.9G   60K  3.9G   1% /mnt/wslg
none           overlay        3.9G     0  3.9G   0% /usr/lib/wsl/lib
rootfs         rootfs         3.8G  2.8M  3.8G   1% /init
none           tmpfs          3.9G  868K  3.8G   1% /run
none           tmpfs          3.9G     0  3.9G   0% /run/lock
none           tmpfs          3.9G     0  3.9G   0% /run/shm
none           overlay        3.9G   80K  3.9G   1% /mnt/wslg/versions.txt
none           overlay        3.9G   80K  3.9G   1% /mnt/wslg/doc
C:\            9p             428G  187G  241G  44% /mnt/c
D:\            9p              30G  321M   30G   2% /mnt/d
tmpfs          tmpfs          3.9G     0  3.9G   0% /tmp
snapfuse       fuse.snapfuse   61M   61M     0 100% /snap/core26/646
snapfuse       fuse.snapfuse   11M   11M     0 100% /snap/htop/6487
snapfuse       fuse.snapfuse   67M   67M     0 100% /snap/core24/1643
snapfuse       fuse.snapfuse  4.7M  4.7M     0 100% /snap/htop/6664
snapfuse       fuse.snapfuse   51M   51M     0 100% /snap/snapd/27710
none           tmpfs          1.0M     0  1.0M   0% /run/credentials/getty@tty1.service
tmpfs          tmpfs          779M   12K  779M   1% /run/user/1000
tmpfs          tmpfs          779M   12K  779M   1% /run/user/0
none           tmpfs          1.0M     0  1.0M   0% /run/credentials/systemd-journald.service
none           tmpfs          1.0M     0  1.0M   0% /run/credentials/systemd-resolved.service
===== DIRECTORY SIZES =====
14M     /home/harish
36K     /home/harish/Linux-Server-Administration
4.0K    /home/harish/Linux-Server-Administration/logs
4.0K    /home/harish/Linux-Server-Administration/users
8.0K    /home/harish/Linux-Server-Administration/scripts
4.0K    /home/harish/Linux-Server-Administration/permissions
4.0K    /home/harish/Linux-Server-Administration/backups
4.0K    /home/harish/Linux-Server-Administration/reports
36K     /home/harish/Linux-Server-Administration
===== MOUNTED FILESYSTEMS =====
TARGET          SOURCE FSTYPE    OPTIONS
/               /dev/sdd
│                      ext4      rw,relatime,discard,errors=remount-ro,data=
├─/usr/lib/modules/6.18.33.2-microsoft-standard-WSL2
│               none   overlay   rw,nosuid,nodev,noatime,lowerdir=/modules,u
├─/mnt/wsl      none   tmpfs     rw,relatime
├─/usr/lib/wsl/drivers
│               drivers
│                      9p        ro,nosuid,nodev,noatime,aname=drivers;fmask
├─/mnt/wslg     none   tmpfs     rw,relatime
│ ├─/mnt/wslg/distro
│ │             /dev/sdd
│ │                    ext4      ro,relatime,discard,errors=remount-ro,data=
│ ├─/mnt/wslg/versions.txt
│ │             none[/etc/versions.txt]
│ │                    overlay   rw,relatime,lowerdir=/systemvhd,upperdir=/s
│ ├─/mnt/wslg/doc
│ │             none[/usr/share/doc]
│ │                    overlay   rw,relatime,lowerdir=/systemvhd,upperdir=/s
│ ├─/mnt/wslg/run/user/0
│ │             tmpfs  tmpfs     rw,nosuid,nodev,relatime,size=796940k,nr_in
│ └─/mnt/wslg/run/user/1000
│               tmpfs  tmpfs     rw,nosuid,nodev,relatime,size=796940k,nr_in
├─/usr/lib/wsl/lib
│               none   overlay   rw,nosuid,nodev,noatime,lowerdir=/gpu_lib_p
├─/init         rootfs[/init]
│                      rootfs    ro,size=3978952k,nr_inodes=994738
├─/dev          none   devtmpfs  rw,nosuid,relatime,size=3978952k,nr_inodes=
│ ├─/dev/pts    devpts devpts    rw,nosuid,noexec,noatime,gid=5,mode=620,ptm
│ ├─/dev/shm    none   tmpfs     rw,nosuid,nodev,noatime
│ ├─/dev/mqueue mqueue mqueue    rw,nosuid,nodev,noexec,relatime
│ └─/dev/hugepages
│               hugetlbfs
│                      hugetlbfs rw,nosuid,nodev,relatime,pagesize=2M
├─/sys          sysfs  sysfs     rw,nosuid,nodev,noexec,noatime
│ ├─/sys/fs/cgroup
│ │             cgroup2
│ │                    cgroup2   rw,nosuid,nodev,noexec,relatime,nsdelegate
│ ├─/sys/kernel/debug
│ │             debugfs
│ │                    debugfs   rw,nosuid,nodev,noexec,relatime
│ ├─/sys/kernel/config
│ │             configfs
│ │                    configfs  rw,nosuid,nodev,noexec,relatime
│ ├─/sys/kernel/tracing
│ │             tracefs
│ │                    tracefs   rw,nosuid,nodev,noexec,relatime
│ └─/sys/fs/fuse/connections
│               fusectl
│                      fusectl   rw,nosuid,nodev,noexec,relatime
├─/proc         proc   proc      rw,nosuid,nodev,noexec,noatime
│ └─/proc/sys/fs/binfmt_misc
│               binfmt_misc
│                      binfmt_mi rw,relatime
├─/run          none   tmpfs     rw,nosuid,nodev,mode=755
│ ├─/run/lock   none   tmpfs     rw,nosuid,nodev,noexec,noatime
│ ├─/run/shm    none   tmpfs     rw,nosuid,nodev,noatime
│ ├─/run/user   none   tmpfs     rw,nosuid,nodev,noexec,noatime,mode=755
│ │ └─/run/user none[/run/user]
│ │   │                tmpfs     rw,relatime
│ │   ├─/run/user/0
│ │   │         tmpfs  tmpfs     rw,nosuid,nodev,relatime,size=796940k,nr_in
│ │   └─/run/user/1000
│ │             tmpfs  tmpfs     rw,nosuid,nodev,relatime,size=796940k,nr_in
│ ├─/run/credentials/systemd-journald.service
│ │             none   tmpfs     ro,nosuid,nodev,noexec,relatime,nosymfollow
│ ├─/run/credentials/systemd-resolved.service
│ │             none   tmpfs     ro,nosuid,nodev,noexec,relatime,nosymfollow
│ ├─/run/snapd/ns
│ │ │           none[/snapd/ns]
│ │ │                  tmpfs     rw,nosuid,nodev,mode=755
│ │ └─/run/snapd/ns/htop.mnt
│ │             nsfs[mnt:[4026532226]]
│ │                    nsfs      rw
│ └─/run/credentials/getty@tty1.service
│               none   tmpfs     ro,nosuid,nodev,noexec,relatime,nosymfollow
├─/tmp/.X11-unix
│               none[/.X11-unix]
│                      tmpfs     ro,relatime
├─/mnt/c        C:\    9p        rw,noatime,aname=drvfs;path=C:\;uid=1000;gi
├─/mnt/d        D:\    9p        rw,noatime,aname=drvfs;path=D:\;uid=1000;gi
├─/tmp          tmpfs  tmpfs     rw,nosuid,nodev,nr_inodes=1048576
│ └─/tmp/.X11-unix
│               none[/.X11-unix]
│                      tmpfs     ro,relatime
└─/snap         /dev/sdd[/snap]
  │                    ext4      rw,relatime,discard,errors=remount-ro,data=
  ├─/snap/core26/646
  │             snapfuse
  │                    fuse.snap ro,nodev,relatime,user_id=0,group_id=0,allo
  ├─/snap/htop/6487
  │             snapfuse
  │                    fuse.snap ro,nodev,relatime,user_id=0,group_id=0,allo
  ├─/snap/core24/1643
  │             snapfuse
  │                    fuse.snap ro,nodev,relatime,user_id=0,group_id=0,allo
  ├─/snap/htop/6664
  │             snapfuse
  │                    fuse.snap ro,nodev,relatime,user_id=0,group_id=0,allo
  └─/snap/snapd/27710
                snapfuse
                       fuse.snap ro,nodev,relatime,user_id=0,group_id=0,allo
NAME MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
sda    8:0    0 356.9M  1 disk
sdb    8:16   0 159.4M  1 disk
sdc    8:32   0     2G  0 disk [SWAP]
sdd    8:48   0     1T  0 disk /snap
                               /mnt/wslg/distro
                               /
===== INODE USAGE =====
Filesystem       Inodes   IUsed    IFree IUse% Mounted on
none             996178       5   996173    1% /usr/lib/modules/6.18.33.2-microsoft-standard-WSL2
none             996178       2   996176    1% /mnt/wsl
drivers             999 -999001  1000000     - /usr/lib/wsl/drivers
/dev/sdd       67108864   46128 67062736    1% /
none             996178      24   996154    1% /mnt/wslg
none             996178       5   996173    1% /usr/lib/wsl/lib
rootfs           994738      12   994726    1% /init
none             996178     605   995573    1% /run
none             996178       2   996176    1% /run/lock
none             996178       1   996177    1% /run/shm
none             996178      53   996125    1% /mnt/wslg/versions.txt
none             996178      53   996125    1% /mnt/wslg/doc
C:\                 999 -999001  1000000     - /mnt/c
D:\                 999 -999001  1000000     - /mnt/d
tmpfs           1048576      11  1048565    1% /tmp
snapfuse           6815    6815        0  100% /snap/core26/646
snapfuse           3707    3707        0  100% /snap/htop/6487
snapfuse          10545   10545        0  100% /snap/core24/1643
snapfuse           3125    3125        0  100% /snap/htop/6664
snapfuse            610     610        0  100% /snap/snapd/27710
none               1024       1     1023    1% /run/credentials/getty@tty1.service
tmpfs            199235      50   199185    1% /run/user/1000
tmpfs            199235      49   199186    1% /run/user/0
none               1024       1     1023    1% /run/credentials/systemd-journald.service
none               1024       1     1023    1% /run/credentials/systemd-resolved.service
===== CREATE STORAGE DIRECTORY =====
===== CREATE SAMPLE FILES =====
===== CREATE TEST FILE =====
10+0 records in
10+0 records out
10485760 bytes (10 MB, 10 MiB) copied, 0.00856784 s, 1.3 GB/s
===== FILE SIZES =====
total 11M
-rw-r--r-- 1 harish harish  31 Dec 13 14:23 file1.txt
-rw-r--r-- 1 harish harish  32 Dec 13 14:23 file2.txt
-rw-r--r-- 1 harish harish  36 Dec 13 14:23 file3.txt
-rw-r--r-- 1 harish harish 10M Dec 13 14:23 testfile.bin
11M     storage-practice/source/
===== GZIP COMPRESSION =====
total 11M
-rw-r--r-- 1 harish harish  31 Dec 13 14:23 file1.txt
-rw-r--r-- 1 harish harish  61 Dec 13 14:23 file1.txt.gz
-rw-r--r-- 1 harish harish  32 Dec 13 14:23 file2.txt
-rw-r--r-- 1 harish harish  36 Dec 13 14:23 file3.txt
-rw-r--r-- 1 harish harish 10M Dec 13 14:23 testfile.bin
===== ZIP COMPRESSION =====
  adding: storage-practice/source/ (stored 0%)
  adding: storage-practice/source/file3.txt (stored 0%)
  adding: storage-practice/source/testfile.bin (deflated 100%)
  adding: storage-practice/source/file1.txt (stored 0%)
  adding: storage-practice/source/file1.txt.gz (stored 0%)
  adding: storage-practice/source/file2.txt (stored 0%)
===== TAR ARCHIVE =====
storage-practice/source/
storage-practice/source/file3.txt
storage-practice/source/testfile.bin
storage-practice/source/file1.txt
storage-practice/source/file1.txt.gz
storage-practice/source/file2.txt
===== TAR GZIP ARCHIVE =====
storage-practice/source/
storage-practice/source/file3.txt
storage-practice/source/testfile.bin
storage-practice/source/file1.txt
storage-practice/source/file1.txt.gz
storage-practice/source/file2.txt
===== ARCHIVE CONTENTS =====
Archive:  storage-practice/archive/files.zip
  Length      Date    Time    Name
---------  ---------- -----   ----
        0  2026-12-13 14:23   storage-practice/source/
       36  2026-12-13 14:23   storage-practice/source/file3.txt
 10485760  2026-12-13 14:23   storage-practice/source/testfile.bin
       31  2026-12-13 14:23   storage-practice/source/file1.txt
       61  2026-12-13 14:23   storage-practice/source/file1.txt.gz
       32  2026-12-13 14:23   storage-practice/source/file2.txt
---------                     -------
 10485920                     6 files
drwxr-xr-x harish/harish     0 2026-12-13 14:23 storage-practice/source/
-rw-r--r-- harish/harish    36 2026-12-13 14:23 storage-practice/source/file3.txt
-rw-r--r-- harish/harish 10485760 2026-12-13 14:23 storage-practice/source/testfile.bin
-rw-r--r-- harish/harish       31 2026-12-13 14:23 storage-practice/source/file1.txt
-rw-r--r-- harish/harish       61 2026-12-13 14:23 storage-practice/source/file1.txt.gz
-rw-r--r-- harish/harish       32 2026-12-13 14:23 storage-practice/source/file2.txt
drwxr-xr-x harish/harish     0 2026-12-13 14:23 storage-practice/source/
-rw-r--r-- harish/harish    36 2026-12-13 14:23 storage-practice/source/file3.txt
-rw-r--r-- harish/harish 10485760 2026-12-13 14:23 storage-practice/source/testfile.bin
-rw-r--r-- harish/harish       31 2026-12-13 14:23 storage-practice/source/file1.txt
-rw-r--r-- harish/harish       61 2026-12-13 14:23 storage-practice/source/file1.txt.gz
-rw-r--r-- harish/harish       32 2026-12-13 14:23 storage-practice/source/file2.txt
===== EXTRACT ZIP =====
Archive:  storage-practice/archive/files.zip
   creating: storage-practice/extracted/storage-practice/source/
 extracting: storage-practice/extracted/storage-practice/source/file3.txt
  inflating: storage-practice/extracted/storage-practice/source/testfile.bin
 extracting: storage-practice/extracted/storage-practice/source/file1.txt
 extracting: storage-practice/extracted/storage-practice/source/file1.txt.gz
 extracting: storage-practice/extracted/storage-practice/source/file2.txt
===== EXTRACT TAR =====
storage-practice/source/
storage-practice/source/file3.txt
storage-practice/source/testfile.bin
storage-practice/source/file1.txt
storage-practice/source/file1.txt.gz
storage-practice/source/file2.txt
===== EXTRACT TAR.GZ =====
storage-practice/source/
storage-practice/source/file3.txt
storage-practice/source/testfile.bin
storage-practice/source/file1.txt
storage-practice/source/file1.txt.gz
storage-practice/source/file2.txt
===== VERIFY EXTRACTED FILES =====
    39139      4 -rw-r--r--   1 harish   harish         36 Dec 13 14:23 storage-practice/extracted/storage-practice/source/file3.txt
    39141  10240 -rw-r--r--   1 harish   harish   10485760 Dec 13 14:23 storage-practice/extracted/storage-practice/source/testfile.bin
    39143      4 -rw-r--r--   1 harish   harish         31 Dec 13 14:23 storage-practice/extracted/storage-practice/source/file1.txt
    39147      4 -rw-r--r--   1 harish   harish         61 Dec 13 14:23 storage-practice/extracted/storage-practice/source/file1.txt.gz
    39149      4 -rw-r--r--   1 harish   harish         32 Dec 13 14:23 storage-practice/extracted/storage-practice/source/file2.txt
    39161      4 -rw-r--r--   1 harish   harish         36 Dec 13 14:23 storage-practice/extracted/tar/storage-practice/source/file3.txt
    39163  10240 -rw-r--r--   1 harish   harish   10485760 Dec 13 14:23 storage-practice/extracted/tar/storage-practice/source/testfile.bin
    39165      4 -rw-r--r--   1 harish   harish         31 Dec 13 14:23 storage-practice/extracted/tar/storage-practice/source/file1.txt
    39169      4 -rw-r--r--   1 harish   harish         61 Dec 13 14:23 storage-practice/extracted/tar/storage-practice/source/file1.txt.gz
    39175      4 -rw-r--r--   1 harish   harish         32 Dec 13 14:23 storage-practice/extracted/tar/storage-practice/source/file2.txt
    39281      4 -rw-r--r--   1 harish   harish         36 Dec 13 14:23 storage-practice/extracted/tar-gz/storage-practice/source/file3.txt
    39283  10240 -rw-r--r--   1 harish   harish   10485760 Dec 13 14:23 storage-practice/extracted/tar-gz/storage-practice/source/testfile.bin
    39287      4 -rw-r--r--   1 harish   harish         31 Dec 13 14:23 storage-practice/extracted/tar-gz/storage-practice/source/file1.txt
    39289      4 -rw-r--r--   1 harish   harish         61 Dec 13 14:23 storage-practice/extracted/tar-gz/storage-practice/source/file1.txt.gz
    39293      4 -rw-r--r--   1 harish   harish         32 Dec 13 14:23 storage-practice/extracted/tar-gz/storage-practice/source/file2.txt
===== ARCHIVE SIZES =====
total 11M
-rw-r--r-- 1 harish harish 11M Dec 13 14:23 files.tar
-rw-r--r-- 1 harish harish 11K Dec 13 14:23 files.tar.gz
-rw-r--r-- 1 harish harish 12K Dec 13 14:23 files.zip
===== FIND LARGE FILES =====
    39141  10240 -rw-r--r--   1 harish   harish   10485760 Dec 13 14:23 /home/harish/Linux-Server-Administration/storage-practice/extracted/storage-practice/source/testfile.bin
    39163  10240 -rw-r--r--   1 harish   harish   10485760 Dec 13 14:23 /home/harish/Linux-Server-Administration/storage-practice/extracted/tar/storage-practice/source/testfile.bin
    39283  10240 -rw-r--r--   1 harish   harish   10485760 Dec 13 14:23 /home/harish/Linux-Server-Administration/storage-practice/extracted/tar-gz/storage-practice/source/testfile.bin
    39129  10252 -rw-r--r--   1 harish   harish   10496000 Dec 13 14:23 /home/harish/Linux-Server-Administration/storage-practice/archive/files.tar
    39121  10240 -rw-r--r--   1 harish   harish   10485760 Dec 13 14:23 /home/harish/Linux-Server-Administration/storage-practice/source/testfile.bin
===== FINAL STORAGE REPORT =====
51M     storage-practice
Filesystem      Size  Used Avail Use% Mounted on
/dev/sdd       1007G  2.8G  953G   1% /
===== PHASE 7 COMMANDS COMPLETED =====
harish@Nithin:~/Linux-Server-Administration$ cd ~/Linux-Server-Administration
nano scripts/backup.sh
harish@Nithin:~/Linux-Server-Administration$ chmod +x scripts/backup.sh
harish@Nithin:~/Linux-Server-Administration$ ./scripts/backup.sh
==================================
LINUX SERVER BACKUP STARTED
==================================
Backup completed successfully!
Backup location: /home/harish/Linux-Server-Administration/backups/linux-server-backup-2026-12-13_14-25-47.tar.gz
==================================
BACKUP FILE DETAILS
-rw-r--r-- 1 harish harish 55K Dec 13 14:25 /home/harish/Linux-Server-Administration/backups/linux-server-backup-2026-12-13_14-25-47.tar.gz
==================================
BACKUP PROCESS COMPLETED
==================================
harish@Nithin:~/Linux-Server-Administration$ ls -lh backups/
total 56K
-rw-r--r-- 1 harish harish 55K Dec 13 14:25 linux-server-backup-2026-12-13_14-25-47.tar.gz
harish@Nithin:~/Linux-Server-Administration$ tar -tzf backups/*.tar.gz
Linux-Server-Administration/
Linux-Server-Administration/file1-backup.txt
Linux-Server-Administration/logs/
Linux-Server-Administration/users/
Linux-Server-Administration/users/rahul.txt
Linux-Server-Administration/storage-practice/
Linux-Server-Administration/storage-practice/extracted/
Linux-Server-Administration/storage-practice/extracted/storage-practice/
Linux-Server-Administration/storage-practice/extracted/storage-practice/source/
Linux-Server-Administration/storage-practice/extracted/storage-practice/source/file3.txt
Linux-Server-Administration/storage-practice/extracted/storage-practice/source/testfile.bin
Linux-Server-Administration/storage-practice/extracted/storage-practice/source/file1.txt
Linux-Server-Administration/storage-practice/extracted/storage-practice/source/file1.txt.gz
Linux-Server-Administration/storage-practice/extracted/storage-practice/source/file2.txt
Linux-Server-Administration/storage-practice/extracted/tar/
Linux-Server-Administration/storage-practice/extracted/tar/storage-practice/
Linux-Server-Administration/storage-practice/extracted/tar/storage-practice/source/
Linux-Server-Administration/storage-practice/extracted/tar/storage-practice/source/file3.txt
Linux-Server-Administration/storage-practice/extracted/tar/storage-practice/source/testfile.bin
Linux-Server-Administration/storage-practice/extracted/tar/storage-practice/source/file1.txt
Linux-Server-Administration/storage-practice/extracted/tar/storage-practice/source/file1.txt.gz
Linux-Server-Administration/storage-practice/extracted/tar/storage-practice/source/file2.txt
Linux-Server-Administration/storage-practice/extracted/tar-gz/
Linux-Server-Administration/storage-practice/extracted/tar-gz/storage-practice/
Linux-Server-Administration/storage-practice/extracted/tar-gz/storage-practice/source/
Linux-Server-Administration/storage-practice/extracted/tar-gz/storage-practice/source/file3.txt
Linux-Server-Administration/storage-practice/extracted/tar-gz/storage-practice/source/testfile.bin
Linux-Server-Administration/storage-practice/extracted/tar-gz/storage-practice/source/file1.txt
Linux-Server-Administration/storage-practice/extracted/tar-gz/storage-practice/source/file1.txt.gz
Linux-Server-Administration/storage-practice/extracted/tar-gz/storage-practice/source/file2.txt
Linux-Server-Administration/storage-practice/archive/
Linux-Server-Administration/storage-practice/archive/files.zip
Linux-Server-Administration/storage-practice/archive/files.tar
Linux-Server-Administration/storage-practice/archive/files.tar.gz
Linux-Server-Administration/storage-practice/source/
Linux-Server-Administration/storage-practice/source/file3.txt
Linux-Server-Administration/storage-practice/source/testfile.bin
Linux-Server-Administration/storage-practice/source/file1.txt
Linux-Server-Administration/storage-practice/source/file1.txt.gz
Linux-Server-Administration/storage-practice/source/file2.txt
Linux-Server-Administration/scripts/
Linux-Server-Administration/scripts/hello.sh
Linux-Server-Administration/scripts/backup.sh
Linux-Server-Administration/server-info.txt
Linux-Server-Administration/file1.txt
Linux-Server-Administration/permissions/
Linux-Server-Administration/backups/
Linux-Server-Administration/backups/linux-server-backup-2026-12-13_14-25-47.tar.gz
Linux-Server-Administration/reports/
Linux-Server-Administration/reports/phase-7-disk-management.txt
harish@Nithin:~/Linux-Server-Administration$ mkdir -p reports/restore-test
harish@Nithin:~/Linux-Server-Administration$ LATEST_BACKUP=$(ls -t backups/linux-server-backup-*.tar.gz | head -1)
tar -xzf "$LATEST_BACKUP" -C reports/restore-test
harish@Nithin:~/Linux-Server-Administration$ ls -la reports/restore-test/Linux-Server-Administration/
total 40
drwxr-xr-x 9 harish harish 4096 Dec 13 14:23 .
drwxr-xr-x 3 harish harish 4096 Dec 13 14:26 ..
drwxr-xr-x 2 harish harish 4096 Dec 13 14:25 backups
-rw-r--r-- 1 harish harish    0 Dec 13 13:34 file1-backup.txt
-rw-r--r-- 1 harish harish    0 Dec 13 13:34 file1.txt
drwxr-xr-x 2 harish harish 4096 Dec 13 13:28 logs
drwxr-xr-x 2 harish harish 4096 Dec 13 13:28 permissions
drwxr-xr-x 2 harish harish 4096 Dec 13 14:23 reports
drwxr-xr-x 2 harish harish 4096 Dec 13 14:25 scripts
-rw-r--r-- 1 harish harish   36 Dec 13 13:31 server-info.txt
drwxr-xr-x 5 harish harish 4096 Dec 13 14:23 storage-practice
drwxr-xr-x 2 harish harish 4096 Dec 13 13:29 users
harish@Nithin:~/Linux-Server-Administration$ cat > reports/phase-8-backup-automation.txt <<'EOF'
PHASE 8 - BASH BACKUP AUTOMATION

Topics Practiced:
1. Bash scripting
2. Variables and date commands
3. Directory creation
4. Automated TAR.GZ backups
5. Backup file verification
6. Backup restoration testing
7. File permissions and execution

Project: Linux Server Administration
EOF
harish@Nithin:~/Linux-Server-Administration$ ps -p 1 -o comm=
sudo service cron status
systemd
● cron.service - Regular background program processing daemon
     Loaded: loaded (/usr/lib/systemd/system/cron.service; enabled; preset:>
     Active: active (running) since Sun 2026-12-13 10:45:25 UTC; 3h 41min a>
 Invocation: 85775bf15dcd49799ab31ea77a62b6e7
       Docs: man:cron(8)
   Main PID: 206 (cron)
      Tasks: 1 (limit: 9326)
     Memory: 2.2M (peak: 6.1M)
        CPU: 2.326s
     CGroup: /system.slice/cron.service
             └─206 /usr/sbin/cron -f -P

Dec 13 14:25:01 Nithin CRON[20340]: (harish) CMD (/home/harish/positional_p>
Dec 13 14:25:01 Nithin CRON[20338]: (CRON) info (No MTA installed, discardi>
Dec 13 14:25:01 Nithin CRON[20338]: pam_unix(cron:session): session closed >
Dec 13 14:26:01 Nithin CRON[20376]: pam_unix(cron:session): session opened >
Dec 13 14:26:01 Nithin CRON[20376]: (CRON) info (No MTA installed, discardi>
Dec 13 14:26:01 Nithin CRON[20376]: pam_unix(cron:session): session closed >
Dec 13 14:27:01 Nithin CRON[20405]: pam_unix(cron:session): session opened >
Dec 13 14:27:01 Nithin CRON[20407]: (harish) CMD (/home/harish/positional_p>
Dec 13 14:27:01 Nithin CRON[20405]: (CRON) info (No MTA installed, discardi>
Dec 13 14:27:01 Nithin CRON[20405]: pam_unix(cron:session): session closed >
lines 1-22/22 (END)
[2]+  Stopped                    sudo service cron status
harish@Nithin:~/Linux-Server-Administration$ cd ~/Linux-Server-Administration

# Create cron log file
touch logs/cron-backup.log

# Give backup script executable permission
chmod +x scripts/backup.sh

# Check current date and time
date

# Check cron service
sudo service cron status

# Check existing cron jobs
crontab -l
Sun Dec 13 14:28:14 UTC 2026
● cron.service - Regular background program processing daemon
     Loaded: loaded (/usr/lib/systemd/system/cron.service; enabled; preset:>
     Active: active (running) since Sun 2026-12-13 10:45:25 UTC; 3h 42min a>
 Invocation: 85775bf15dcd49799ab31ea77a62b6e7
       Docs: man:cron(8)
   Main PID: 206 (cron)
      Tasks: 1 (limit: 9326)
     Memory: 1.8M (peak: 6.1M)
        CPU: 2.334s
     CGroup: /system.slice/cron.service
             └─206 /usr/sbin/cron -f -P

Dec 13 14:26:01 Nithin CRON[20376]: (CRON) info (No MTA installed, discardi>
Dec 13 14:26:01 Nithin CRON[20376]: pam_unix(cron:session): session closed >
Dec 13 14:27:01 Nithin CRON[20405]: pam_unix(cron:session): session opened >
Dec 13 14:27:01 Nithin CRON[20407]: (harish) CMD (/home/harish/positional_p>
Dec 13 14:27:01 Nithin CRON[20405]: (CRON) info (No MTA installed, discardi>
Dec 13 14:27:01 Nithin CRON[20405]: pam_unix(cron:session): session closed >
Dec 13 14:28:01 Nithin CRON[20451]: pam_unix(cron:session): session opened >
Dec 13 14:28:01 Nithin CRON[20453]: (harish) CMD (/home/harish/positional_p>
Dec 13 14:28:01 Nithin CRON[20451]: (CRON) info (No MTA installed, discardi>
Dec 13 14:28:01 Nithin CRON[20451]: pam_unix(cron:session): session closed >
lines 1-22/22 (END)
[3]+  Stopped                    sudo service cron status
# Edit this file to introduce tasks to be run by cron.

# Each task to run has to be defined through a single line
# indicating with different fields when the task will be run
# and what command to run for the task
#
# To define the time you can provide concrete values for
# minute (m), hour (h), day of month (dom), month (mon),
# and day of week (dow) or use '*' in these fields (for 'any').
#
# Notice that tasks will be started based on the cron's system
# daemon's notion of time and timezones.
#
# Output of the crontab jobs (including errors) is sent through
# email to the user the crontab file belongs to (unless redirected).
#
# For example, you can run a backup of all your user accounts
# at 5 a.m every week with:
# 0 5 * * 1 tar -zcf /var/backups/home.tgz /home/
#
# For more information see the manual pages of crontab(5) and cron(8)
#
# m h  dom mon dow   command
* * * * * /home/harish/positional_parameter/cron/ping1.sh >> /home/harish/positional_parameter/cron/output.txt
harish@Nithin:~/Linux-Server-Administration$ crontab -e
crontab: installing new crontab
harish@Nithin:~/Linux-Server-Administration$ crontab -e
crontab: installing new crontab
harish@Nithin:~/Linux-Server-Administration$ cd ~/Linux-Server-Administration

cat logs/cron-backup.log

ls -lh backups/
total 56K
-rw-r--r-- 1 harish harish 55K Dec 13 14:25 linux-server-backup-2026-12-13_14-25-47.tar.gz
harish@Nithin:~/Linux-Server-Administration$ crontab -e
No modification made
harish@Nithin:~/Linux-Server-Administration$ cat logs/cron-backup.log
ls -lh backups/
==================================
LINUX SERVER BACKUP STARTED
==================================
Backup completed successfully!
Backup location: /home/harish/Linux-Server-Administration/backups/linux-server-backup-2026-12-13_14-30-01.tar.gz
==================================
BACKUP FILE DETAILS
-rw-rw-r-- 1 harish harish 116K Dec 13 14:30 /home/harish/Linux-Server-Administration/backups/linux-server-backup-2026-12-13_14-30-01.tar.gz
==================================
BACKUP PROCESS COMPLETED
==================================
total 172K
-rw-r--r-- 1 harish harish  55K Dec 13 14:25 linux-server-backup-2026-12-13_14-25-47.tar.gz
-rw-rw-r-- 1 harish harish 116K Dec 13 14:30 linux-server-backup-2026-12-13_14-30-01.tar.gz
harish@Nithin:~/Linux-Server-Administration$
harish@Nithin:~/Linux-Server-Administration$
cd ~/Linux-Server-Administration || exit 1

echo "===== 1. USER SECURITY ====="
whoami
id
groups
sudo -l

echo "===== 2. CHECK USER ACCOUNTS ====="
getent passwd | cut -d: -f1

echo "===== 3. CREATE SECURITY PRACTICE FILES ====="
mkdir -p security-practice/private
mkdir -p security-practice/public

echo "Confidential practice information" > security-practice/private/secret.txt
echo "Public information" > security-practice/public/info.txt

echo "===== 4. APPLY FILE PERMISSIONS ====="
chmod 700 security-practice/private
chmod 600 security-practice/private/secret.txt
chmod 755 security-practice/public
chmod 644 security-practice/public/info.txt

echo "===== 5. VERIFY PERMISSIONS ====="
ls -ld security-practice/private
ls -l security-practice/private/
ls -ld security-practice/public
ls -l security-practice/public/

echo "===== 6. CHECK WORLD-WRITABLE FILES ====="
find security-practice -type f -perm -0002 -ls

echo "===== 7. CHECK FIREWALL STATUS ====="
if command -v ufw >/dev/null 2>&1; then
    sudo ufw status verbose
else
    echo "UFW is not installed. Firewall status check skipped."
fi

echo "===== 8. CHECK OPEN NETWORK PORTS ====="
sudo ss -tulpen

echo "===== 9. CHECK NGINX CONFIGURATION ====="
sudo nginx -t

echo "===== 10. CHECK NGINX SERVICE ====="
sudo systemctl status nginx --no-pager

echo "===== 11. CHECK AUTHENTICATION LOGS ====="
sudo journalctl -u systemd-logind -n 15 --no-pager

echo "===== 12. CHECK SYSTEM ERROR LOGS ====="
sudo journalctl -p 3 -xb --no-pager | tail -n 20

echo "===== 13. CHECK AVAILABLE SECURITY UPDATES ====="
sudo apt list --upgradable

echo "===== 14. SAVE PHASE 10 REPORT ====="
cat > reports/phase-10-security-firewall.txt <<'EOF'
PHASE 10 - LINUX SERVER SECURITY AND FIREWALL

Topics Practiced:
1. Linux user and group inspection
2. Sudo privilege inspection
3. File permission management
4. Directory permission management
5. World-writable file auditing
6. Firewall status inspection
7. Open-port monitoring
8. Nginx configuration validation
9. Authentication log inspection
10. System error log inspection
11. Available security update inspection

Project: Linux Server Administration
EOF

echo "===== PHASE 10 COMMANDS COMPLETED ====="
===== 1. USER SECURITY =====
harish
uid=1000(harish) gid=1000(harish) groups=1000(harish),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),100(users),1002(z),1004(p),1006(devops)
harish adm cdrom sudo dip plugdev users z p devops
User harish may run the following commands on Nithin:
    (ALL : ALL) ALL
===== 2. CHECK USER ACCOUNTS =====
root
daemon
bin
sys
sync
games
man
lp
mail
news
uucp
proxy
www-data
backup
list
irc
_apt
nobody
systemd-network
dhcpcd
messagebus
syslog
systemd-resolve
_chrony
landscape
polkitd
harish
appu
abc
yashwanth
yashwant
uiui
rekha
shashank
aishu
sumanth
rtyu
rt
devuser
===== 3. CREATE SECURITY PRACTICE FILES =====
===== 4. APPLY FILE PERMISSIONS =====
===== 5. VERIFY PERMISSIONS =====
drwx------ 2 harish harish 4096 Dec 13 14:31 security-practice/private
total 4
-rw------- 1 harish harish 34 Dec 13 14:31 secret.txt
drwxr-xr-x 2 harish harish 4096 Dec 13 14:31 security-practice/public
total 4
-rw-r--r-- 1 harish harish 19 Dec 13 14:31 info.txt
===== 6. CHECK WORLD-WRITABLE FILES =====
===== 7. CHECK FIREWALL STATUS =====
UFW is not installed. Firewall status check skipped.
===== 8. CHECK OPEN NETWORK PORTS =====
Netid  State   Recv-Q  Send-Q     Local Address:Port     Peer Address:Port  Process                                                                     
udp    UNCONN  0       0             127.0.0.54:53            0.0.0.0:*      users:(("systemd-resolve",pid=15680,fd=19))                                 uid:989 ino:54148 sk:1001 cgroup:/system.slice/systemd-resolved.service <->
udp    UNCONN  0       0          127.0.0.53%lo:53            0.0.0.0:*      users:(("systemd-resolve",pid=15680,fd=17))                                 uid:989 ino:54146 sk:1002 cgroup:/system.slice/systemd-resolved.service <->
udp    UNCONN  0       0         10.255.255.254:53            0.0.0.0:*                                                                                  ino:7177 sk:1003 cgroup:/ <->
udp    UNCONN  0       0              127.0.0.1:323           0.0.0.0:*      users:(("chronyd",pid=307,fd=4))                                            ino:2500 sk:1004 cgroup:/system.slice/chrony.service <->
udp    UNCONN  0       0              127.0.0.1:323           0.0.0.0:*                                                                                  ino:4532 sk:1005 cgroup:/ <->
udp    UNCONN  0       0                  [::1]:323              [::]:*                                                                                  ino:4533 sk:1006 cgroup:/ v6only:1 <->
udp    UNCONN  0       0                  [::1]:323              [::]:*      users:(("chronyd",pid=307,fd=5))                                            ino:2501 sk:1007 cgroup:/system.slice/chrony.service v6only:1 <->
tcp    LISTEN  0       1000      10.255.255.254:53            0.0.0.0:*                                                                                  ino:7178 sk:1 cgroup:/ <->
tcp    LISTEN  0       4096          127.0.0.54:53            0.0.0.0:*      users:(("systemd-resolve",pid=15680,fd=20))                                 uid:989 ino:54149 sk:8 cgroup:/system.slice/systemd-resolved.service <->
tcp    LISTEN  0       511              0.0.0.0:8082          0.0.0.0:*      users:(("nginx",pid=20137,fd=33),("nginx",pid=20136,fd=33),("nginx",pid=20135,fd=33),("nginx",pid=20134,fd=33),("nginx",pid=20132,fd=33),("nginx",pid=20131,fd=33),("nginx",pid=20130,fd=33),("nginx",pid=20127,fd=33),("nginx",pid=20125,fd=33),("nginx",pid=20123,fd=33),("nginx",pid=20122,fd=33),("nginx",pid=20121,fd=33),("nginx",pid=11223,fd=33)) ino:79654 sk:2001 cgroup:/system.slice/nginx.service <->
tcp    LISTEN  0       511              0.0.0.0:80            0.0.0.0:*      users:(("nginx",pid=20137,fd=5),("nginx",pid=20136,fd=5),("nginx",pid=20135,fd=5),("nginx",pid=20134,fd=5),("nginx",pid=20132,fd=5),("nginx",pid=20131,fd=5),("nginx",pid=20130,fd=5),("nginx",pid=20127,fd=5),("nginx",pid=20125,fd=5),("nginx",pid=20123,fd=5),("nginx",pid=20122,fd=5),("nginx",pid=20121,fd=5),("nginx",pid=11223,fd=5)) ino:40621 sk:6 cgroup:/system.slice/nginx.service <->
tcp    LISTEN  0       4096       127.0.0.53%lo:53            0.0.0.0:*      users:(("systemd-resolve",pid=15680,fd=18))                                 uid:989 ino:54147 sk:9 cgroup:/system.slice/systemd-resolved.service <->
tcp    LISTEN  0       511                 [::]:8082             [::]:*      users:(("nginx",pid=20137,fd=34),("nginx",pid=20136,fd=34),("nginx",pid=20135,fd=34),("nginx",pid=20134,fd=34),("nginx",pid=20132,fd=34),("nginx",pid=20131,fd=34),("nginx",pid=20130,fd=34),("nginx",pid=20127,fd=34),("nginx",pid=20125,fd=34),("nginx",pid=20123,fd=34),("nginx",pid=20122,fd=34),("nginx",pid=20121,fd=34),("nginx",pid=11223,fd=34)) ino:79655 sk:2002 cgroup:/system.slice/nginx.service v6only:1 <->
tcp    LISTEN  0       511                 [::]:80               [::]:*      users:(("nginx",pid=20137,fd=6),("nginx",pid=20136,fd=6),("nginx",pid=20135,fd=6),("nginx",pid=20134,fd=6),("nginx",pid=20132,fd=6),("nginx",pid=20131,fd=6),("nginx",pid=20130,fd=6),("nginx",pid=20127,fd=6),("nginx",pid=20125,fd=6),("nginx",pid=20123,fd=6),("nginx",pid=20122,fd=6),("nginx",pid=20121,fd=6),("nginx",pid=11223,fd=6)) ino:40622 sk:7 cgroup:/system.slice/nginx.service v6only:1 <->
===== 9. CHECK NGINX CONFIGURATION =====
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
===== 10. CHECK NGINX SERVICE =====
● nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled; preset: enabled)
     Active: active (running) since Sun 2026-12-13 13:25:18 UTC; 1h 6min ago
 Invocation: dd9a78d0d8434c098c24c93885c0df7c
       Docs: man:nginx(8)
    Process: 20119 ExecReload=/usr/sbin/nginx -g daemon on; master_process on; -s reload (code=exited, status=0/SUCCESS)
   Main PID: 11223 (nginx)
      Tasks: 13 (limit: 9326)
     Memory: 11M (peak: 24.2M)
        CPU: 372ms
     CGroup: /system.slice/nginx.service
             ├─11223 "nginx: master process /usr/sbin/nginx -g daemon on; m…
             ├─20121 "nginx: worker process"
             ├─20122 "nginx: worker process"
             ├─20123 "nginx: worker process"
             ├─20125 "nginx: worker process"
             ├─20127 "nginx: worker process"
             ├─20130 "nginx: worker process"
             ├─20131 "nginx: worker process"
             ├─20132 "nginx: worker process"
             ├─20134 "nginx: worker process"
             ├─20135 "nginx: worker process"
             ├─20136 "nginx: worker process"
             └─20137 "nginx: worker process"

Dec 13 13:25:18 Nithin systemd[1]: Starting nginx.service - A high perf…r...
Dec 13 13:25:18 Nithin systemd[1]: Started nginx.service - A high perfo…ver.
Dec 13 14:21:04 Nithin systemd[1]: Reloading nginx.service - A high per…r...
Dec 13 14:21:04 Nithin nginx[20119]: 2026/12/13 14:21:04 [notice] 20119…rted
Dec 13 14:21:04 Nithin systemd[1]: Reloaded nginx.service - A high perf…ver.
Hint: Some lines were ellipsized, use -l to show in full.
===== 11. CHECK AUTHENTICATION LOGS =====
Dec 13 13:42:46 Nithin systemd-logind[222]: Removed session c7.
Dec 13 13:42:56 Nithin systemd-logind[222]: Removed session c8.
Dec 13 13:44:43 Nithin systemd-logind[222]: New session 'c9' of user 'devuser' with class 'user' and type 'tty'.
Dec 13 13:44:43 Nithin systemd-logind[222]: New session 'c10' of user 'devuser' with class 'manager' and type 'unspecified'.
Dec 13 13:45:08 Nithin systemd-logind[222]: Session c9 logged out. Waiting for processes to exit.
Dec 13 13:45:08 Nithin systemd-logind[222]: Removed session c9.
Dec 13 13:45:18 Nithin systemd-logind[222]: Removed session c10.
Dec 13 13:46:07 Nithin systemd-logind[222]: New session 'c11' of user 'devuser' with class 'user' and type 'tty'.
Dec 13 13:46:07 Nithin systemd-logind[222]: New session 'c12' of user 'devuser' with class 'manager' and type 'unspecified'.
Dec 13 13:46:24 Nithin systemd-logind[222]: Session c11 logged out. Waiting for processes to exit.
Dec 13 13:46:24 Nithin systemd-logind[222]: Removed session c11.
Dec 13 13:46:28 Nithin systemd-logind[222]: New session 'c13' of user 'devuser' with class 'user' and type 'tty'.
Dec 13 13:47:22 Nithin systemd-logind[222]: Session c13 logged out. Waiting for processes to exit.
Dec 13 13:47:22 Nithin systemd-logind[222]: Removed session c13.
Dec 13 13:47:32 Nithin systemd-logind[222]: Removed session c12.
===== 12. CHECK SYSTEM ERROR LOGS =====
Dec 13 11:15:43 Nithin (ubuntu-insights)[1204]: ubuntu-insights-upload.service: Failed to set up mount namespacing: /root/.cache: No such file or directory
Dec 13 11:15:43 Nithin (ubuntu-insights)[1204]: ubuntu-insights-upload.service: Failed at step NAMESPACE spawning /usr/bin/ubuntu-insights: No such file or directory
░░ Subject: Process /usr/bin/ubuntu-insights could not be executed
░░ Defined-By: systemd
░░ Support: http://www.ubuntu.com/support
░░
░░ The process /usr/bin/ubuntu-insights could not be executed and failed.
░░
░░ The error number returned by this process is 2.
Dec 13 11:15:43 Nithin systemd[915]: Failed to start ubuntu-insights-upload.service - "Upload collected and matured platform reports using Ubuntu Insights while respecting consent".
░░ Subject: A start job for unit UNIT has failed
░░ Defined-By: systemd
░░ Support: http://www.ubuntu.com/support
░░
░░ A start job for unit UNIT has finished with a failure.
░░
░░ The job identifier is 68 and the job result is failed.
Dec 13 13:12:10 Nithin unknown: WSL (157) ERROR: CheckConnection: getaddrinfo() failed: -5
Dec 13 13:13:29 Nithin unknown: WSL (157) ERROR: CheckConnection: connect() failed: 101
Dec 13 13:22:49 Nithin unknown: WSL (157) ERROR: CheckConnection: connect() failed: 101
===== 13. CHECK AVAILABLE SECURITY UPDATES =====
===== 14. SAVE PHASE 10 REPORT =====
===== PHASE 10 COMMANDS COMPLETED =====
harish@Nithin:~/Linux-Server-Administration$
harish@Nithin:~/Linux-Server-Administration$
#!/bin/bash

cd ~/Linux-Server-Administration || exit 1

echo "===== 1. SYSTEM INFORMATION ====="
hostname
uname -a
uptime
date

echo "===== 2. CPU INFORMATION ====="
lscpu
nproc

echo "===== 3. CPU AND PROCESS MONITORING ====="
ps aux --sort=-%cpu | head -10
ps -ef | head -15

echo "===== 4. MEMORY MONITORING ====="
free -h
cat /proc/meminfo | head -15

echo "===== 5. DISK MONITORING ====="
df -h
df -Th

echo "===== 6. DIRECTORY STORAGE MONITORING ====="
du -sh ~
du -sh ~/Linux-Server-Administration
du -h --max-depth=1 ~/Linux-Server-Administration

echo "===== 7. PROCESS MONITORING ====="
ps -ef | grep '[n]ginx'
pgrep -a nginx
pidof nginx

echo "===== 8. NETWORK MONITORING ====="
ip addr
ip route
ss -tuln

echo "===== 9. NETWORK CONNECTION TEST ====="
ping -c 4 google.com

echo "===== 10. NGINX SERVICE MONITORING ====="
sudo systemctl status nginx --no-pager

echo "===== 11. WEB SERVER RESPONSE CHECK ====="
curl -I http://localhost
curl -I http://localhost:8082

echo "===== 12. NGINX ACCESS LOG ====="
sudo tail -n 10 /var/log/nginx/access.log

echo "===== 13. NGINX ERROR LOG ====="
sudo tail -n 10 /var/log/nginx/error.log

echo "===== 14. SYSTEM RESOURCE MONITORING ====="
vmstat 1 5

echo "===== 15. SYSTEM LOAD MONITORING ====="
cat /proc/loadavg

echo "===== 16. SYSTEM JOURNAL MONITORING ====="
sudo journalctl -p 3 -n 15 --no-pager

echo "===== 17. SAVE PHASE 11 REPORT ====="
cat > reports/phase-11-system-monitoring.txt <<'EOF'
PHASE 11 - LINUX SYSTEM MONITORING

Topics Practiced:
1. System information monitoring
2. CPU information and process monitoring
3. RAM and memory monitoring
4. Disk space monitoring
5. Directory storage monitoring
6. Process monitoring using ps and pgrep
7. Network monitoring using ip and ss
8. Network connectivity testing
9. Nginx service monitoring
10. Web server response verification
11. Nginx access and error log monitoring
12. System performance monitoring using vmstat
13. System load monitoring
14. System journal inspection

Project: Linux Server Administration
EOF

echo "===== PHASE 11 COMMANDS COMPLETED ====="
===== 1. SYSTEM INFORMATION =====
Nithin
Linux Nithin 6.18.33.2-microsoft-standard-WSL2 #1 SMP PREEMPT_DYNAMIC Thu Jun 18 21:54:43 UTC 2026 x86_64 GNU/Linux
 14:33:52 up  3:47,  2 users,  load average: 0.04, 0.03, 0.00
Sun Dec 13 14:33:52 UTC 2026
===== 2. CPU INFORMATION =====
Architecture:                x86_64
  CPU op-mode(s):            32-bit, 64-bit
  Address sizes:             39 bits physical, 48 bits virtual
  Byte Order:                Little Endian
CPU(s):                      12
  On-line CPU(s) list:       0-11
Vendor ID:                   GenuineIntel
  Model name:                Intel(R) Core(TM) 5 120U
    CPU family:              6
    Model:                   186
    Thread(s) per core:      2
    Core(s) per socket:      6
    Socket(s):               1
    Stepping:                3
    BogoMIPS:                4992.00
    Flags:                   fpu vme de pse tsc msr pae mce cx8 apic sep mtr
                             r pge mca cmov pat pse36 clflush mmx fxsr sse s
                             se2 ss ht syscall nx pdpe1gb rdtscp lm constant
                             _tsc rep_good nopl xtopology tsc_reliable nonst
                             op_tsc cpuid tsc_known_freq pni pclmulqdq vmx s
                             sse3 fma cx16 pcid sse4_1 sse4_2 x2apic movbe p
                             opcnt tsc_deadline_timer aes xsave avx f16c rdr
                             and hypervisor lahf_lm abm 3dnowprefetch ssbd i
                             brs ibpb stibp ibrs_enhanced tpr_shadow ept vpi
                             d ept_ad fsgsbase tsc_adjust bmi1 avx2 smep bmi
                             2 erms invpcid rdseed adx smap clflushopt clwb
                             sha_ni xsaveopt xsavec xgetbv1 xsaves avx_vnni
                             vnmi umip waitpkg gfni vaes vpclmulqdq rdpid mo
                             vdiri movdir64b fsrm md_clear serialize ibt flu
                             sh_l1d arch_capabilities
Virtualization features:
  Virtualization:            VT-x
  Hypervisor vendor:         Microsoft
  Virtualization type:       full
Caches (sum of all):
  L1d:                       288 KiB (6 instances)
  L1i:                       192 KiB (6 instances)
  L2:                        7.5 MiB (6 instances)
  L3:                        12 MiB (1 instance)
NUMA:
  NUMA node(s):              1
  NUMA node0 CPU(s):         0-11
Vulnerabilities:
  Gather data sampling:      Not affected
  Ghostwrite:                Not affected
  Indirect target selection: Not affected
  Itlb multihit:             Not affected
  L1tf:                      Not affected
  Mds:                       Not affected
  Meltdown:                  Not affected
  Mmio stale data:           Not affected
  Old microcode:             Not affected
  Reg file data sampling:    Vulnerable: No microcode
  Retbleed:                  Mitigation; Enhanced IBRS
  Spec rstack overflow:      Not affected
  Spec store bypass:         Mitigation; Speculative Store Bypass disabled v
                             ia prctl
  Spectre v1:                Mitigation; usercopy/swapgs barriers and __user
                              pointer sanitization
  Spectre v2:                Mitigation; Enhanced / Automatic IBRS; IBPB con
                             ditional; PBRSB-eIBRS SW sequence; BHI BHI_DIS_
                             S
  Srbds:                     Not affected
  Tsa:                       Not affected
  Tsx async abort:           Not affected
  Vmscape:                   Not affected
12
===== 3. CPU AND PROCESS MONITORING =====
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root       20089  0.0  0.1  17540  9152 pts/5    T+   14:20   0:00 systemctl status nginx.service
root           1  0.0  0.1  24888 13852 ?        Ss   10:46   0:05 /usr/lib/systemd/systemd --system --deserialize=8
harish     19744  0.0  0.0   6892  6348 pts/4    Ss   14:10   0:00 -bash
root       15224  0.0  0.1  35024  9056 ?        Ss   13:25   0:00 /usr/lib/systemd/systemd-udevd
root         174  0.0  0.1 380412 11780 ?        Ssl  10:46   0:02 snapfuse /var/lib/snapd/snaps/snapd_27710.snap /snap/snapd/27710 -o ro,nodev,allow_other,suid
root       16719  0.0  0.5 2111716 45380 ?       Ssl  13:25   0:00 /usr/lib/snapd/snapd
root       20422  0.0  0.1 1792300 15260 ?       Ssl  14:27   0:00 /usr/libexec/wsl-pro-service
root       11377  0.0  0.2  67032 19068 ?        S<s  13:25   0:00 /usr/lib/systemd/systemd-journald
root       19743  0.0  0.0   3196  1260 ?        S    14:10   0:00 /init
UID          PID    PPID  C STIME TTY          TIME CMD
root           1       0  0 10:46 ?        00:00:05 /usr/lib/systemd/systemd --system --deserialize=8
root           2       1  0 10:46 hvc0     00:00:00 /init
root           7       2  0 10:46 hvc0     00:00:00 plan9 --control-socket 7 --log-level 4 --server-fd 8 --pipe-fd 10 --log-truncate
root         161       1  0 10:46 ?        00:00:00 snapfuse /var/lib/snapd/snaps/core26_646.snap /snap/core26/646 -o ro,nodev,allow_other,suid
root         162       1  0 10:46 ?        00:00:00 snapfuse /var/lib/snapd/snaps/htop_6487.snap /snap/htop/6487 -o ro,nodev,allow_other,suid
root         163       1  0 10:46 ?        00:00:00 snapfuse /var/lib/snapd/snaps/core24_1643.snap /snap/core24/1643 -o ro,nodev,allow_other,suid
root         171       1  0 10:46 ?        00:00:00 snapfuse /var/lib/snapd/snaps/htop_6664.snap /snap/htop/6664 -o ro,nodev,allow_other,suid
root         174       1  0 10:46 ?        00:00:02 snapfuse /var/lib/snapd/snaps/snapd_27710.snap /snap/snapd/27710 -o ro,nodev,allow_other,suid
root         205       1  0 10:46 ?        00:00:00 /bin/sh /usr/lib/systemd/scripts/chronyd-starter.sh -n -F 1
root         206       1  0 10:46 ?        00:00:00 /usr/sbin/cron -f -P
message+     207       1  0 10:46 ?        00:00:00 @dbus-daemon --system --address=systemd: --nofork --nopidfile --systemd-activation --syslog-only
root         213       1  0 10:46 ?        00:00:00 /usr/bin/python3 /usr/bin/networkd-dispatcher --run-startup-triggers
root         222       1  0 10:46 ?        00:00:00 /usr/lib/systemd/systemd-logind
root         252       1  0 10:46 tty1     00:00:00 /usr/sbin/agetty --noreset --noclear --issue-file=/etc/issue:/etc/issue.d:/run/issue.d:/usr/lib/issue.d - linux
===== 4. MEMORY MONITORING =====
               total        used        free      shared  buff/cache   available
Mem:           7.6Gi       666Mi       5.6Gi       3.9Mi       1.5Gi       6.9Gi
Swap:          2.0Gi          0B       2.0Gi
MemTotal:        7969424 kB
MemFree:         5897744 kB
MemAvailable:    7284060 kB
Buffers:           16780 kB
Cached:          1471664 kB
SwapCached:            0 kB
Active:           425888 kB
Inactive:        1235724 kB
Active(anon):       3080 kB
Inactive(anon):   173920 kB
Active(file):     422808 kB
Inactive(file):  1061804 kB
Unevictable:           0 kB
Mlocked:               0 kB
SwapTotal:       2097152 kB
===== 5. DISK MONITORING =====
Filesystem      Size  Used Avail Use% Mounted on
none            3.9G     0  3.9G   0% /usr/lib/modules/6.18.33.2-microsoft-standard-WSL2
none            3.9G  4.0K  3.9G   1% /mnt/wsl
drivers         428G  187G  241G  44% /usr/lib/wsl/drivers
/dev/sdd       1007G  2.8G  953G   1% /
none            3.9G   60K  3.9G   1% /mnt/wslg
none            3.9G     0  3.9G   0% /usr/lib/wsl/lib
rootfs          3.8G  2.8M  3.8G   1% /init
none            3.9G  872K  3.8G   1% /run
none            3.9G     0  3.9G   0% /run/lock
none            3.9G     0  3.9G   0% /run/shm
none            3.9G   80K  3.9G   1% /mnt/wslg/versions.txt
none            3.9G   80K  3.9G   1% /mnt/wslg/doc
C:\             428G  187G  241G  44% /mnt/c
D:\              30G  321M   30G   2% /mnt/d
tmpfs           3.9G     0  3.9G   0% /tmp
snapfuse         61M   61M     0 100% /snap/core26/646
snapfuse         11M   11M     0 100% /snap/htop/6487
snapfuse         67M   67M     0 100% /snap/core24/1643
snapfuse        4.7M  4.7M     0 100% /snap/htop/6664
snapfuse         51M   51M     0 100% /snap/snapd/27710
none            1.0M     0  1.0M   0% /run/credentials/getty@tty1.service
tmpfs           779M   12K  779M   1% /run/user/1000
tmpfs           779M   12K  779M   1% /run/user/0
none            1.0M     0  1.0M   0% /run/credentials/systemd-journald.service
none            1.0M     0  1.0M   0% /run/credentials/systemd-resolved.service
Filesystem     Type           Size  Used Avail Use% Mounted on
none           overlay        3.9G     0  3.9G   0% /usr/lib/modules/6.18.33.2-microsoft-standard-WSL2
none           tmpfs          3.9G  4.0K  3.9G   1% /mnt/wsl
drivers        9p             428G  187G  241G  44% /usr/lib/wsl/drivers
/dev/sdd       ext4          1007G  2.8G  953G   1% /
none           tmpfs          3.9G   60K  3.9G   1% /mnt/wslg
none           overlay        3.9G     0  3.9G   0% /usr/lib/wsl/lib
rootfs         rootfs         3.8G  2.8M  3.8G   1% /init
none           tmpfs          3.9G  872K  3.8G   1% /run
none           tmpfs          3.9G     0  3.9G   0% /run/lock
none           tmpfs          3.9G     0  3.9G   0% /run/shm
none           overlay        3.9G   80K  3.9G   1% /mnt/wslg/versions.txt
none           overlay        3.9G   80K  3.9G   1% /mnt/wslg/doc
C:\            9p             428G  187G  241G  44% /mnt/c
D:\            9p              30G  321M   30G   2% /mnt/d
tmpfs          tmpfs          3.9G     0  3.9G   0% /tmp
snapfuse       fuse.snapfuse   61M   61M     0 100% /snap/core26/646
snapfuse       fuse.snapfuse   11M   11M     0 100% /snap/htop/6487
snapfuse       fuse.snapfuse   67M   67M     0 100% /snap/core24/1643
snapfuse       fuse.snapfuse  4.7M  4.7M     0 100% /snap/htop/6664
snapfuse       fuse.snapfuse   51M   51M     0 100% /snap/snapd/27710
none           tmpfs          1.0M     0  1.0M   0% /run/credentials/getty@tty1.service
tmpfs          tmpfs          779M   12K  779M   1% /run/user/1000
tmpfs          tmpfs          779M   12K  779M   1% /run/user/0
none           tmpfs          1.0M     0  1.0M   0% /run/credentials/systemd-journald.service
none           tmpfs          1.0M     0  1.0M   0% /run/credentials/systemd-resolved.service
===== 6. DIRECTORY STORAGE MONITORING =====
115M    /home/harish
102M    /home/harish/Linux-Server-Administration
8.0K    /home/harish/Linux-Server-Administration/logs
4.0K    /home/harish/Linux-Server-Administration/users
51M     /home/harish/Linux-Server-Administration/storage-practice
12K     /home/harish/Linux-Server-Administration/scripts
4.0K    /home/harish/Linux-Server-Administration/permissions
720K    /home/harish/Linux-Server-Administration/backups
20K     /home/harish/Linux-Server-Administration/security-practice
51M     /home/harish/Linux-Server-Administration/reports
102M    /home/harish/Linux-Server-Administration
===== 7. PROCESS MONITORING =====
root       11223       1  0 13:25 ?        00:00:00 nginx: master process /usr/sbin/nginx -g daemon on; master_process on;
root       20086   19744  0 14:20 pts/4    00:00:00 sudo service nginx status
root       20088   20086  0 14:20 pts/5    00:00:00 sudo service nginx status
root       20089   20088  0 14:20 pts/5    00:00:00 systemctl status nginx.service
www-data   20121   11223  0 14:21 ?        00:00:00 nginx: worker process
www-data   20122   11223  0 14:21 ?        00:00:00 nginx: worker process
www-data   20123   11223  0 14:21 ?        00:00:00 nginx: worker process
www-data   20125   11223  0 14:21 ?        00:00:00 nginx: worker process
www-data   20127   11223  0 14:21 ?        00:00:00 nginx: worker process
www-data   20130   11223  0 14:21 ?        00:00:00 nginx: worker process
www-data   20131   11223  0 14:21 ?        00:00:00 nginx: worker process
www-data   20132   11223  0 14:21 ?        00:00:00 nginx: worker process
www-data   20134   11223  0 14:21 ?        00:00:00 nginx: worker process
www-data   20135   11223  0 14:21 ?        00:00:00 nginx: worker process
www-data   20136   11223  0 14:21 ?        00:00:00 nginx: worker process
www-data   20137   11223  0 14:21 ?        00:00:00 nginx: worker process
11223 nginx: master process /usr/sbin/nginx -g daemon on; master_process on;
20121 nginx: worker process
20122 nginx: worker process
20123 nginx: worker process
20125 nginx: worker process
20127 nginx: worker process
20130 nginx: worker process
20131 nginx: worker process
20132 nginx: worker process
20134 nginx: worker process
20135 nginx: worker process
20136 nginx: worker process
20137 nginx: worker process
20137 20136 20135 20134 20132 20131 20130 20127 20125 20123 20122 20121 11223
===== 8. NETWORK MONITORING =====
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet 10.255.255.254/32 brd 10.255.255.254 scope global lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host proto kernel_lo
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 00:15:5d:29:79:2b brd ff:ff:ff:ff:ff:ff
    altname enx00155d29792b
    inet 172.29.206.137/20 brd 172.29.207.255 scope global eth0
       valid_lft forever preferred_lft forever
    inet6 fe80::215:5dff:fe29:792b/64 scope link proto kernel_ll
       valid_lft forever preferred_lft forever
default via 172.29.192.1 dev eth0 proto kernel
172.29.192.0/20 dev eth0 proto kernel scope link src 172.29.206.137
Netid  State   Recv-Q  Send-Q     Local Address:Port     Peer Address:Port
udp    UNCONN  0       0             127.0.0.54:53            0.0.0.0:*
udp    UNCONN  0       0          127.0.0.53%lo:53            0.0.0.0:*
udp    UNCONN  0       0         10.255.255.254:53            0.0.0.0:*
udp    UNCONN  0       0              127.0.0.1:323           0.0.0.0:*
udp    UNCONN  0       0              127.0.0.1:323           0.0.0.0:*
udp    UNCONN  0       0                  [::1]:323              [::]:*
udp    UNCONN  0       0                  [::1]:323              [::]:*
tcp    LISTEN  0       1000      10.255.255.254:53            0.0.0.0:*
tcp    LISTEN  0       4096          127.0.0.54:53            0.0.0.0:*
tcp    LISTEN  0       511              0.0.0.0:8082          0.0.0.0:*
tcp    LISTEN  0       511              0.0.0.0:80            0.0.0.0:*
tcp    LISTEN  0       4096       127.0.0.53%lo:53            0.0.0.0:*
tcp    LISTEN  0       511                 [::]:8082             [::]:*
tcp    LISTEN  0       511                 [::]:80               [::]:*
===== 9. NETWORK CONNECTION TEST =====
PING google.com (142.250.77.110) 56(84) bytes of data.
64 bytes from pnmaaa-aq-in-f14.1e100.net (142.250.77.110): icmp_seq=1 ttl=112 time=52.5 ms
64 bytes from pnmaaa-aq-in-f14.1e100.net (142.250.77.110): icmp_seq=2 ttl=112 time=55.8 ms
64 bytes from pnmaaa-aq-in-f14.1e100.net (142.250.77.110): icmp_seq=3 ttl=112 time=176 ms
64 bytes from pnmaaa-aq-in-f14.1e100.net (142.250.77.110): icmp_seq=4 ttl=112 time=51.2 ms

--- google.com ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3003ms
rtt min/avg/max/mdev = 51.240/83.823/175.773/53.113 ms
===== 10. NGINX SERVICE MONITORING =====
● nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled; preset: enabled)
     Active: active (running) since Sun 2026-12-13 13:25:18 UTC; 1h 8min ago
 Invocation: dd9a78d0d8434c098c24c93885c0df7c
       Docs: man:nginx(8)
    Process: 20119 ExecReload=/usr/sbin/nginx -g daemon on; master_process on; -s reload (code=exited, status=0/SUCCESS)
   Main PID: 11223 (nginx)
      Tasks: 13 (limit: 9326)
     Memory: 10.9M (peak: 24.2M)
        CPU: 372ms
     CGroup: /system.slice/nginx.service
             ├─11223 "nginx: master process /usr/sbin/nginx -g daemon on; m…
             ├─20121 "nginx: worker process"
             ├─20122 "nginx: worker process"
             ├─20123 "nginx: worker process"
             ├─20125 "nginx: worker process"
             ├─20127 "nginx: worker process"
             ├─20130 "nginx: worker process"
             ├─20131 "nginx: worker process"
             ├─20132 "nginx: worker process"
             ├─20134 "nginx: worker process"
             ├─20135 "nginx: worker process"
             ├─20136 "nginx: worker process"
             └─20137 "nginx: worker process"

Dec 13 13:25:18 Nithin systemd[1]: Starting nginx.service - A high perf…r...
Dec 13 13:25:18 Nithin systemd[1]: Started nginx.service - A high perfo…ver.
Dec 13 14:21:04 Nithin systemd[1]: Reloading nginx.service - A high per…r...
Dec 13 14:21:04 Nithin nginx[20119]: 2026/12/13 14:21:04 [notice] 20119…rted
Dec 13 14:21:04 Nithin systemd[1]: Reloaded nginx.service - A high perf…ver.
Hint: Some lines were ellipsized, use -l to show in full.
===== 11. WEB SERVER RESPONSE CHECK =====
HTTP/1.1 200 OK
Server: nginx/1.28.3 (Ubuntu)
Date: Sun, 13 Dec 2026 14:33:56 GMT
Content-Type: text/html
Content-Length: 880
Last-Modified: Sun, 13 Dec 2026 14:01:44 GMT
Connection: keep-alive
ETag: "6b1ea548-370"
Accept-Ranges: bytes

HTTP/1.1 200 OK
Server: nginx/1.28.3 (Ubuntu)
Date: Sun, 13 Dec 2026 14:33:56 GMT
Content-Type: text/html
Content-Length: 251
Last-Modified: Sun, 13 Dec 2026 14:11:26 GMT
Connection: keep-alive
ETag: "6b1ea78e-fb"
Accept-Ranges: bytes

===== 12. NGINX ACCESS LOG =====
::1 - - [13/Dec/2026:14:07:16 +0000] "GET /favicon.ico HTTP/1.1" 404 197 "http://localhost/" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36"
::1 - - [13/Dec/2026:14:15:30 +0000] "GET / HTTP/1.1" 200 251 "-" "curl/8.18.0"
::1 - - [13/Dec/2026:14:15:42 +0000] "GET / HTTP/1.1" 200 202 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36"
::1 - - [13/Dec/2026:14:15:43 +0000] "GET /favicon.ico HTTP/1.1" 404 197 "http://localhost:8082/" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36"
::1 - - [13/Dec/2026:14:16:31 +0000] "HEAD / HTTP/1.1" 200 0 "-" "curl/8.18.0"
::1 - - [13/Dec/2026:14:16:40 +0000] "HEAD / HTTP/1.1" 200 0 "-" "curl/8.18.0"
::1 - - [13/Dec/2026:14:21:04 +0000] "HEAD / HTTP/1.1" 200 0 "-" "curl/8.18.0"
::1 - - [13/Dec/2026:14:21:04 +0000] "HEAD / HTTP/1.1" 200 0 "-" "curl/8.18.0"
::1 - - [13/Dec/2026:14:33:56 +0000] "HEAD / HTTP/1.1" 200 0 "-" "curl/8.18.0"
::1 - - [13/Dec/2026:14:33:56 +0000] "HEAD / HTTP/1.1" 200 0 "-" "curl/8.18.0"
===== 13. NGINX ERROR LOG =====
2026/10/03 10:32:34 [notice] 1482#1482: using inherited sockets from "5;6;"
2026/12/13 13:25:26 [notice] 11223#11223: using inherited sockets from "5;6;"
===== 14. SYSTEM RESOURCE MONITORING =====
procs -----------memory---------- ---swap-- -----io---- -system-- -------cpu-------
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st gu
 0  0      0 5895892  16780 1554544    0    0   163   181  134    0  0  0 100  0  0  0
 0  0      0 5896048  16780 1554640    0    0     0     0  122   56  0  0 100  0  0  0
 0  0      0 5896312  16780 1554644    0    0     0     0   79   52  0  0 100  0  0  0
 0  0      0 5896720  16788 1554644    0    0     0    36  109   85  0  0 100  0  0  0
 0  0      0 5897600  16788 1554644    0    0     0    44   89   45  0  0 100  0  0  0
===== 15. SYSTEM LOAD MONITORING =====
0.04 0.02 0.00 1/321 20867
===== 16. SYSTEM JOURNAL MONITORING =====
Dec 13 10:45:23 Nithin kernel: misc dxg: dxgk: dxgkio_is_feature_enabled: Ioctl failed: -22
Dec 13 10:45:23 Nithin kernel: misc dxg: dxgk: dxgkio_query_adapter_info: Ioctl failed: -22
Dec 13 10:45:23 Nithin kernel: misc dxg: dxgk: dxgkio_query_adapter_info: Ioctl failed: -22
Dec 13 10:45:23 Nithin kernel: misc dxg: dxgk: dxgkio_query_adapter_info: Ioctl failed: -22
Dec 13 10:45:23 Nithin kernel: misc dxg: dxgk: dxgkio_query_adapter_info: Ioctl failed: -2
Dec 13 10:45:27 Nithin unknown: WSL (157) ERROR: CheckConnection: getaddrinfo() failed: -5
Dec 13 11:12:43 Nithin (ubuntu-insights)[1169]: ubuntu-insights-collect.service: Failed to set up mount namespacing: /root/.cache: No such file or directory
Dec 13 11:12:43 Nithin (ubuntu-insights)[1169]: ubuntu-insights-collect.service: Failed at step NAMESPACE spawning /usr/bin/ubuntu-insights: No such file or directory
Dec 13 11:12:43 Nithin systemd[915]: Failed to start ubuntu-insights-collect.service - "Collect platform report using Ubuntu Insights while respecting consent".
Dec 13 11:15:43 Nithin (ubuntu-insights)[1204]: ubuntu-insights-upload.service: Failed to set up mount namespacing: /root/.cache: No such file or directory
Dec 13 11:15:43 Nithin (ubuntu-insights)[1204]: ubuntu-insights-upload.service: Failed at step NAMESPACE spawning /usr/bin/ubuntu-insights: No such file or directory
Dec 13 11:15:43 Nithin systemd[915]: Failed to start ubuntu-insights-upload.service - "Upload collected and matured platform reports using Ubuntu Insights while respecting consent".
Dec 13 13:12:10 Nithin unknown: WSL (157) ERROR: CheckConnection: getaddrinfo() failed: -5
Dec 13 13:13:29 Nithin unknown: WSL (157) ERROR: CheckConnection: connect() failed: 101
Dec 13 13:22:49 Nithin unknown: WSL (157) ERROR: CheckConnection: connect() failed: 101
===== 17. SAVE PHASE 11 REPORT =====
===== PHASE 11 COMMANDS COMPLETED =====
harish@Nithin:~/Linux-Server-Administration$
harish@Nithin:~/Linux-Server-Administration$
#!/bin/bash

cd ~/Linux-Server-Administration || exit 1

echo "===== 1. CHECK SYSTEM STATUS ====="
uptime
free -h
df -h

echo "===== 2. CHECK RUNNING SERVICES ====="
systemctl --failed --no-pager
sudo systemctl status nginx --no-pager

echo "===== 3. CHECK NGINX CONFIGURATION ====="
sudo nginx -t

echo "===== 4. CHECK NGINX PROCESS ====="
pgrep -a nginx
ps -ef | grep '[n]ginx'

echo "===== 5. CHECK PORT AVAILABILITY ====="
sudo ss -ltnp
sudo ss -ltnp | grep -E ':80|:8082'

echo "===== 6. CHECK WEBSITE RESPONSE ====="
curl -I --max-time 5 http://localhost
curl -I --max-time 5 http://localhost:8082

echo "===== 7. CHECK DNS RESOLUTION ====="
getent hosts google.com
dig google.com

echo "===== 8. CHECK NETWORK CONNECTIVITY ====="
ping -c 4 8.8.8.8
ping -c 4 google.com

echo "===== 9. CHECK ROUTING ====="
ip route

echo "===== 10. CHECK DISK SPACE ====="
df -h
df -i

echo "===== 11. FIND LARGE PROJECT DIRECTORIES ====="
du -h --max-depth=1 ~/Linux-Server-Administration

echo "===== 12. CHECK FILE PERMISSIONS ====="
ls -ld ~/Linux-Server-Administration
ls -l scripts/
ls -ld security-practice/private
ls -l security-practice/private/

echo "===== 13. CHECK NGINX ACCESS LOGS ====="
sudo tail -n 15 /var/log/nginx/access.log

echo "===== 14. CHECK NGINX ERROR LOGS ====="
sudo tail -n 15 /var/log/nginx/error.log

echo "===== 15. CHECK SYSTEM ERROR LOGS ====="
sudo journalctl -p 3 -n 20 --no-pager

echo "===== 16. CHECK RECENT NGINX EVENTS ====="
sudo journalctl -u nginx -n 20 --no-pager

echo "===== 17. CHECK CRON SERVICE ====="
sudo systemctl status cron --no-pager

echo "===== 18. CHECK BACKUP FILES ====="
ls -lh backups/

echo "===== 19. SAVE PHASE 12 REPORT ====="
cat > reports/phase-12-troubleshooting.txt <<'EOF'
PHASE 12 - LINUX SERVER TROUBLESHOOTING

Topics Practiced:
1. System health checks
2. Failed service identification
3. Nginx service troubleshooting
4. Nginx configuration validation
5. Process troubleshooting
6. Port and listening socket checks
7. Website response testing
8. DNS troubleshooting
9. Network connectivity troubleshooting
10. Routing inspection
11. Disk space and inode checks
12. File permission troubleshooting
13. Nginx access and error log analysis
14. System journal inspection
15. Cron service verification
16. Backup file verification

Project: Linux Server Administration
EOF

echo "===== PHASE 12 COMMANDS COMPLETED ====="
===== 1. CHECK SYSTEM STATUS =====
 14:35:55 up  3:49,  2 users,  load average: 0.03, 0.03, 0.00
               total        used        free      shared  buff/cache   available
Mem:           7.6Gi       665Mi       5.6Gi       3.9Mi       1.5Gi       7.0Gi
Swap:          2.0Gi          0B       2.0Gi
Filesystem      Size  Used Avail Use% Mounted on
none            3.9G     0  3.9G   0% /usr/lib/modules/6.18.33.2-microsoft-standard-WSL2
none            3.9G  4.0K  3.9G   1% /mnt/wsl
drivers         428G  187G  241G  44% /usr/lib/wsl/drivers
/dev/sdd       1007G  2.8G  953G   1% /
none            3.9G   60K  3.9G   1% /mnt/wslg
none            3.9G     0  3.9G   0% /usr/lib/wsl/lib
rootfs          3.8G  2.8M  3.8G   1% /init
none            3.9G  872K  3.8G   1% /run
none            3.9G     0  3.9G   0% /run/lock
none            3.9G     0  3.9G   0% /run/shm
none            3.9G   80K  3.9G   1% /mnt/wslg/versions.txt
none            3.9G   80K  3.9G   1% /mnt/wslg/doc
C:\             428G  187G  241G  44% /mnt/c
D:\              30G  321M   30G   2% /mnt/d
tmpfs           3.9G     0  3.9G   0% /tmp
snapfuse         61M   61M     0 100% /snap/core26/646
snapfuse         11M   11M     0 100% /snap/htop/6487
snapfuse         67M   67M     0 100% /snap/core24/1643
snapfuse        4.7M  4.7M     0 100% /snap/htop/6664
snapfuse         51M   51M     0 100% /snap/snapd/27710
none            1.0M     0  1.0M   0% /run/credentials/getty@tty1.service
tmpfs           779M   12K  779M   1% /run/user/1000
tmpfs           779M   12K  779M   1% /run/user/0
none            1.0M     0  1.0M   0% /run/credentials/systemd-journald.service
none            1.0M     0  1.0M   0% /run/credentials/systemd-resolved.service
===== 2. CHECK RUNNING SERVICES =====
  UNIT LOAD ACTIVE SUB DESCRIPTION

0 loaded units listed.
● nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled; preset: enabled)
     Active: active (running) since Sun 2026-12-13 13:25:18 UTC; 1h 10min ago
 Invocation: dd9a78d0d8434c098c24c93885c0df7c
       Docs: man:nginx(8)
    Process: 20119 ExecReload=/usr/sbin/nginx -g daemon on; master_process on; -s reload (code=exited, status=0/SUCCESS)
   Main PID: 11223 (nginx)
      Tasks: 13 (limit: 9326)
     Memory: 10.6M (peak: 24.2M)
        CPU: 375ms
     CGroup: /system.slice/nginx.service
             ├─11223 "nginx: master process /usr/sbin/nginx -g daemon on; m…
             ├─20121 "nginx: worker process"
             ├─20122 "nginx: worker process"
             ├─20123 "nginx: worker process"
             ├─20125 "nginx: worker process"
             ├─20127 "nginx: worker process"
             ├─20130 "nginx: worker process"
             ├─20131 "nginx: worker process"
             ├─20132 "nginx: worker process"
             ├─20134 "nginx: worker process"
             ├─20135 "nginx: worker process"
             ├─20136 "nginx: worker process"
             └─20137 "nginx: worker process"

Dec 13 13:25:18 Nithin systemd[1]: Starting nginx.service - A high perf…r...
Dec 13 13:25:18 Nithin systemd[1]: Started nginx.service - A high perfo…ver.
Dec 13 14:21:04 Nithin systemd[1]: Reloading nginx.service - A high per…r...
Dec 13 14:21:04 Nithin nginx[20119]: 2026/12/13 14:21:04 [notice] 20119…rted
Dec 13 14:21:04 Nithin systemd[1]: Reloaded nginx.service - A high perf…ver.
Hint: Some lines were ellipsized, use -l to show in full.
===== 3. CHECK NGINX CONFIGURATION =====
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
===== 4. CHECK NGINX PROCESS =====
11223 nginx: master process /usr/sbin/nginx -g daemon on; master_process on;
20121 nginx: worker process
20122 nginx: worker process
20123 nginx: worker process
20125 nginx: worker process
20127 nginx: worker process
20130 nginx: worker process
20131 nginx: worker process
20132 nginx: worker process
20134 nginx: worker process
20135 nginx: worker process
20136 nginx: worker process
20137 nginx: worker process
root       11223       1  0 13:25 ?        00:00:00 nginx: master process /usr/sbin/nginx -g daemon on; master_process on;
root       20086   19744  0 14:20 pts/4    00:00:00 sudo service nginx status
root       20088   20086  0 14:20 pts/5    00:00:00 sudo service nginx status
root       20089   20088  0 14:20 pts/5    00:00:00 systemctl status nginx.service
www-data   20121   11223  0 14:21 ?        00:00:00 nginx: worker process
www-data   20122   11223  0 14:21 ?        00:00:00 nginx: worker process
www-data   20123   11223  0 14:21 ?        00:00:00 nginx: worker process
www-data   20125   11223  0 14:21 ?        00:00:00 nginx: worker process
www-data   20127   11223  0 14:21 ?        00:00:00 nginx: worker process
www-data   20130   11223  0 14:21 ?        00:00:00 nginx: worker process
www-data   20131   11223  0 14:21 ?        00:00:00 nginx: worker process
www-data   20132   11223  0 14:21 ?        00:00:00 nginx: worker process
www-data   20134   11223  0 14:21 ?        00:00:00 nginx: worker process
www-data   20135   11223  0 14:21 ?        00:00:00 nginx: worker process
www-data   20136   11223  0 14:21 ?        00:00:00 nginx: worker process
www-data   20137   11223  0 14:21 ?        00:00:00 nginx: worker process
===== 5. CHECK PORT AVAILABILITY =====
State    Recv-Q   Send-Q       Local Address:Port       Peer Address:Port   Process
LISTEN   0        1000        10.255.255.254:53              0.0.0.0:*      
LISTEN   0        4096            127.0.0.54:53              0.0.0.0:*       users:(("systemd-resolve",pid=15680,fd=20))
LISTEN   0        511                0.0.0.0:8082            0.0.0.0:*       users:(("nginx",pid=20137,fd=33),("nginx",pid=20136,fd=33),("nginx",pid=20135,fd=33),("nginx",pid=20134,fd=33),("nginx",pid=20132,fd=33),("nginx",pid=20131,fd=33),("nginx",pid=20130,fd=33),("nginx",pid=20127,fd=33),("nginx",pid=20125,fd=33),("nginx",pid=20123,fd=33),("nginx",pid=20122,fd=33),("nginx",pid=20121,fd=33),("nginx",pid=11223,fd=33))
LISTEN   0        511                0.0.0.0:80              0.0.0.0:*       users:(("nginx",pid=20137,fd=5),("nginx",pid=20136,fd=5),("nginx",pid=20135,fd=5),("nginx",pid=20134,fd=5),("nginx",pid=20132,fd=5),("nginx",pid=20131,fd=5),("nginx",pid=20130,fd=5),("nginx",pid=20127,fd=5),("nginx",pid=20125,fd=5),("nginx",pid=20123,fd=5),("nginx",pid=20122,fd=5),("nginx",pid=20121,fd=5),("nginx",pid=11223,fd=5))
LISTEN   0        4096         127.0.0.53%lo:53              0.0.0.0:*       users:(("systemd-resolve",pid=15680,fd=18))
LISTEN   0        511                   [::]:8082               [::]:*       users:(("nginx",pid=20137,fd=34),("nginx",pid=20136,fd=34),("nginx",pid=20135,fd=34),("nginx",pid=20134,fd=34),("nginx",pid=20132,fd=34),("nginx",pid=20131,fd=34),("nginx",pid=20130,fd=34),("nginx",pid=20127,fd=34),("nginx",pid=20125,fd=34),("nginx",pid=20123,fd=34),("nginx",pid=20122,fd=34),("nginx",pid=20121,fd=34),("nginx",pid=11223,fd=34))
LISTEN   0        511                   [::]:80                 [::]:*       users:(("nginx",pid=20137,fd=6),("nginx",pid=20136,fd=6),("nginx",pid=20135,fd=6),("nginx",pid=20134,fd=6),("nginx",pid=20132,fd=6),("nginx",pid=20131,fd=6),("nginx",pid=20130,fd=6),("nginx",pid=20127,fd=6),("nginx",pid=20125,fd=6),("nginx",pid=20123,fd=6),("nginx",pid=20122,fd=6),("nginx",pid=20121,fd=6),("nginx",pid=11223,fd=6))
LISTEN 0      511           0.0.0.0:8082      0.0.0.0:*    users:(("nginx",pid=20137,fd=33),("nginx",pid=20136,fd=33),("nginx",pid=20135,fd=33),("nginx",pid=20134,fd=33),("nginx",pid=20132,fd=33),("nginx",pid=20131,fd=33),("nginx",pid=20130,fd=33),("nginx",pid=20127,fd=33),("nginx",pid=20125,fd=33),("nginx",pid=20123,fd=33),("nginx",pid=20122,fd=33),("nginx",pid=20121,fd=33),("nginx",pid=11223,fd=33))
LISTEN 0      511           0.0.0.0:80        0.0.0.0:*    users:(("nginx",pid=20137,fd=5),("nginx",pid=20136,fd=5),("nginx",pid=20135,fd=5),("nginx",pid=20134,fd=5),("nginx",pid=20132,fd=5),("nginx",pid=20131,fd=5),("nginx",pid=20130,fd=5),("nginx",pid=20127,fd=5),("nginx",pid=20125,fd=5),("nginx",pid=20123,fd=5),("nginx",pid=20122,fd=5),("nginx",pid=20121,fd=5),("nginx",pid=11223,fd=5))
LISTEN 0      511              [::]:8082         [::]:*    users:(("nginx",pid=20137,fd=34),("nginx",pid=20136,fd=34),("nginx",pid=20135,fd=34),("nginx",pid=20134,fd=34),("nginx",pid=20132,fd=34),("nginx",pid=20131,fd=34),("nginx",pid=20130,fd=34),("nginx",pid=20127,fd=34),("nginx",pid=20125,fd=34),("nginx",pid=20123,fd=34),("nginx",pid=20122,fd=34),("nginx",pid=20121,fd=34),("nginx",pid=11223,fd=34))
LISTEN 0      511              [::]:80           [::]:*    users:(("nginx",pid=20137,fd=6),("nginx",pid=20136,fd=6),("nginx",pid=20135,fd=6),("nginx",pid=20134,fd=6),("nginx",pid=20132,fd=6),("nginx",pid=20131,fd=6),("nginx",pid=20130,fd=6),("nginx",pid=20127,fd=6),("nginx",pid=20125,fd=6),("nginx",pid=20123,fd=6),("nginx",pid=20122,fd=6),("nginx",pid=20121,fd=6),("nginx",pid=11223,fd=6))
===== 6. CHECK WEBSITE RESPONSE =====
HTTP/1.1 200 OK
Server: nginx/1.28.3 (Ubuntu)
Date: Sun, 13 Dec 2026 14:35:55 GMT
Content-Type: text/html
Content-Length: 880
Last-Modified: Sun, 13 Dec 2026 14:01:44 GMT
Connection: keep-alive
ETag: "6b1ea548-370"
Accept-Ranges: bytes

HTTP/1.1 200 OK
Server: nginx/1.28.3 (Ubuntu)
Date: Sun, 13 Dec 2026 14:35:55 GMT
Content-Type: text/html
Content-Length: 251
Last-Modified: Sun, 13 Dec 2026 14:11:26 GMT
Connection: keep-alive
ETag: "6b1ea78e-fb"
Accept-Ranges: bytes

===== 7. CHECK DNS RESOLUTION =====
2404:6800:4007:80b::200e google.com

; <<>> DiG 9.20.24-1ubuntu0.5-Ubuntu <<>> google.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 65353
;; flags: qr rd ra ad; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 0

;; QUESTION SECTION:
;google.com.                    IN      A

;; ANSWER SECTION:
google.com.             71      IN      A       142.251.221.174

;; Query time: 11 msec
;; SERVER: 10.255.255.254#53(10.255.255.254) (UDP)
;; WHEN: Sun Dec 13 14:35:56 UTC 2026
;; MSG SIZE  rcvd: 44

===== 8. CHECK NETWORK CONNECTIVITY =====
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=112 time=36.1 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=112 time=53.9 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=112 time=52.9 ms
64 bytes from 8.8.8.8: icmp_seq=4 ttl=112 time=56.7 ms

--- 8.8.8.8 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3005ms
rtt min/avg/max/mdev = 36.131/49.883/56.672/8.061 ms
PING google.com (142.251.221.174) 56(84) bytes of data.
64 bytes from pnmaaa-au-in-f14.1e100.net (142.251.221.174): icmp_seq=1 ttl=112 time=42.7 ms
64 bytes from pnmaaa-au-in-f14.1e100.net (142.251.221.174): icmp_seq=2 ttl=112 time=38.0 ms
64 bytes from pnmaaa-au-in-f14.1e100.net (142.251.221.174): icmp_seq=3 ttl=112 time=56.3 ms
64 bytes from pnmaaa-au-in-f14.1e100.net (142.251.221.174): icmp_seq=4 ttl=112 time=58.0 ms

--- google.com ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3005ms
rtt min/avg/max/mdev = 38.036/48.756/57.992/8.587 ms
===== 9. CHECK ROUTING =====
default via 172.29.192.1 dev eth0 proto kernel
172.29.192.0/20 dev eth0 proto kernel scope link src 172.29.206.137
===== 10. CHECK DISK SPACE =====
Filesystem      Size  Used Avail Use% Mounted on
none            3.9G     0  3.9G   0% /usr/lib/modules/6.18.33.2-microsoft-standard-WSL2
none            3.9G  4.0K  3.9G   1% /mnt/wsl
drivers         428G  187G  241G  44% /usr/lib/wsl/drivers
/dev/sdd       1007G  2.8G  953G   1% /
none            3.9G   60K  3.9G   1% /mnt/wslg
none            3.9G     0  3.9G   0% /usr/lib/wsl/lib
rootfs          3.8G  2.8M  3.8G   1% /init
none            3.9G  872K  3.8G   1% /run
none            3.9G     0  3.9G   0% /run/lock
none            3.9G     0  3.9G   0% /run/shm
none            3.9G   80K  3.9G   1% /mnt/wslg/versions.txt
none            3.9G   80K  3.9G   1% /mnt/wslg/doc
C:\             428G  187G  241G  44% /mnt/c
D:\              30G  321M   30G   2% /mnt/d
tmpfs           3.9G     0  3.9G   0% /tmp
snapfuse         61M   61M     0 100% /snap/core26/646
snapfuse         11M   11M     0 100% /snap/htop/6487
snapfuse         67M   67M     0 100% /snap/core24/1643
snapfuse        4.7M  4.7M     0 100% /snap/htop/6664
snapfuse         51M   51M     0 100% /snap/snapd/27710
none            1.0M     0  1.0M   0% /run/credentials/getty@tty1.service
tmpfs           779M   12K  779M   1% /run/user/1000
tmpfs           779M   12K  779M   1% /run/user/0
none            1.0M     0  1.0M   0% /run/credentials/systemd-journald.service
none            1.0M     0  1.0M   0% /run/credentials/systemd-resolved.service
Filesystem       Inodes   IUsed    IFree IUse% Mounted on
none             996178       5   996173    1% /usr/lib/modules/6.18.33.2-microsoft-standard-WSL2
none             996178       2   996176    1% /mnt/wsl
drivers             999 -999001  1000000     - /usr/lib/wsl/drivers
/dev/sdd       67108864   46236 67062628    1% /
none             996178      24   996154    1% /mnt/wslg
none             996178       5   996173    1% /usr/lib/wsl/lib
rootfs           994738      12   994726    1% /init
none             996178     607   995571    1% /run
none             996178       2   996176    1% /run/lock
none             996178       1   996177    1% /run/shm
none             996178      53   996125    1% /mnt/wslg/versions.txt
none             996178      53   996125    1% /mnt/wslg/doc
C:\                 999 -999001  1000000     - /mnt/c
D:\                 999 -999001  1000000     - /mnt/d
tmpfs           1048576      13  1048563    1% /tmp
snapfuse           6815    6815        0  100% /snap/core26/646
snapfuse           3707    3707        0  100% /snap/htop/6487
snapfuse          10545   10545        0  100% /snap/core24/1643
snapfuse           3125    3125        0  100% /snap/htop/6664
snapfuse            610     610        0  100% /snap/snapd/27710
none               1024       1     1023    1% /run/credentials/getty@tty1.service
tmpfs            199235      50   199185    1% /run/user/1000
tmpfs            199235      49   199186    1% /run/user/0
none               1024       1     1023    1% /run/credentials/systemd-journald.service
none               1024       1     1023    1% /run/credentials/systemd-resolved.service
===== 11. FIND LARGE PROJECT DIRECTORIES =====
8.0K    /home/harish/Linux-Server-Administration/logs
4.0K    /home/harish/Linux-Server-Administration/users
51M     /home/harish/Linux-Server-Administration/storage-practice
12K     /home/harish/Linux-Server-Administration/scripts
4.0K    /home/harish/Linux-Server-Administration/permissions
5.1M    /home/harish/Linux-Server-Administration/backups
20K     /home/harish/Linux-Server-Administration/security-practice
51M     /home/harish/Linux-Server-Administration/reports
106M    /home/harish/Linux-Server-Administration
===== 12. CHECK FILE PERMISSIONS =====
drwxr-xr-x 10 harish harish 4096 Dec 13 14:31 /home/harish/Linux-Server-Administration
total 8
-rwxr-xr-x 1 harish  harish  1100 Dec 13 14:25 backup.sh
-rwxr-xr-x 1 devuser devuser   89 Dec 13 13:37 hello.sh
drwx------ 2 harish harish 4096 Dec 13 14:31 security-practice/private
total 4
-rw------- 1 harish harish 34 Dec 13 14:31 secret.txt
===== 13. CHECK NGINX ACCESS LOGS =====
127.0.0.1 - - [13/Dec/2026:14:02:09 +0000] "GET / HTTP/1.1" 200 461 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36"
::1 - - [13/Dec/2026:14:03:04 +0000] "HEAD / HTTP/1.1" 200 0 "-" "curl/8.18.0"
::1 - - [13/Dec/2026:14:07:16 +0000] "GET / HTTP/1.1" 200 461 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36"
::1 - - [13/Dec/2026:14:07:16 +0000] "GET /favicon.ico HTTP/1.1" 404 197 "http://localhost/" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36"
::1 - - [13/Dec/2026:14:15:30 +0000] "GET / HTTP/1.1" 200 251 "-" "curl/8.18.0"
::1 - - [13/Dec/2026:14:15:42 +0000] "GET / HTTP/1.1" 200 202 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36"
::1 - - [13/Dec/2026:14:15:43 +0000] "GET /favicon.ico HTTP/1.1" 404 197 "http://localhost:8082/" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36"
::1 - - [13/Dec/2026:14:16:31 +0000] "HEAD / HTTP/1.1" 200 0 "-" "curl/8.18.0"
::1 - - [13/Dec/2026:14:16:40 +0000] "HEAD / HTTP/1.1" 200 0 "-" "curl/8.18.0"
::1 - - [13/Dec/2026:14:21:04 +0000] "HEAD / HTTP/1.1" 200 0 "-" "curl/8.18.0"
::1 - - [13/Dec/2026:14:21:04 +0000] "HEAD / HTTP/1.1" 200 0 "-" "curl/8.18.0"
::1 - - [13/Dec/2026:14:33:56 +0000] "HEAD / HTTP/1.1" 200 0 "-" "curl/8.18.0"
::1 - - [13/Dec/2026:14:33:56 +0000] "HEAD / HTTP/1.1" 200 0 "-" "curl/8.18.0"
::1 - - [13/Dec/2026:14:35:55 +0000] "HEAD / HTTP/1.1" 200 0 "-" "curl/8.18.0"
::1 - - [13/Dec/2026:14:35:55 +0000] "HEAD / HTTP/1.1" 200 0 "-" "curl/8.18.0"
===== 14. CHECK NGINX ERROR LOGS =====
2026/10/03 10:32:34 [notice] 1482#1482: using inherited sockets from "5;6;"
2026/12/13 13:25:26 [notice] 11223#11223: using inherited sockets from "5;6;"
===== 15. CHECK SYSTEM ERROR LOGS =====
Dec 09 17:42:56 Nithin unknown: WSL (161) ERROR: Broken pipe @C:/__w/1/s/src/shared/inc\SocketChannel.h:183 (SendMessage)
Dec 09 17:42:56 Nithin unknown: WSL (161 - ) ERROR: RunPortTracker:453: Failed to start the guest side of the localhost relay
Dec 09 17:42:58 Nithin systemd[1]: Failed unmounting init.mount - /init.
Dec 09 17:42:58 Nithin systemd[1]: Failed unmounting tmp-.X11\x2dunix.mount - /tmp/.X11-unix.
-- Boot 9777d0f9a6b94161bf8f92c6fd58ca0b --
Dec 13 10:45:23 Nithin kernel: PCI: Fatal: No config space access function found
Dec 13 10:45:23 Nithin kernel: misc dxg: dxgk: dxgkio_is_feature_enabled: Ioctl failed: -22
Dec 13 10:45:23 Nithin kernel: misc dxg: dxgk: dxgkio_query_adapter_info: Ioctl failed: -22
Dec 13 10:45:23 Nithin kernel: misc dxg: dxgk: dxgkio_query_adapter_info: Ioctl failed: -22
Dec 13 10:45:23 Nithin kernel: misc dxg: dxgk: dxgkio_query_adapter_info: Ioctl failed: -22
Dec 13 10:45:23 Nithin kernel: misc dxg: dxgk: dxgkio_query_adapter_info: Ioctl failed: -2
Dec 13 10:45:27 Nithin unknown: WSL (157) ERROR: CheckConnection: getaddrinfo() failed: -5
Dec 13 11:12:43 Nithin (ubuntu-insights)[1169]: ubuntu-insights-collect.service: Failed to set up mount namespacing: /root/.cache: No such file or directory
Dec 13 11:12:43 Nithin (ubuntu-insights)[1169]: ubuntu-insights-collect.service: Failed at step NAMESPACE spawning /usr/bin/ubuntu-insights: No such file or directory
Dec 13 11:12:43 Nithin systemd[915]: Failed to start ubuntu-insights-collect.service - "Collect platform report using Ubuntu Insights while respecting consent".
Dec 13 11:15:43 Nithin (ubuntu-insights)[1204]: ubuntu-insights-upload.service: Failed to set up mount namespacing: /root/.cache: No such file or directory
Dec 13 11:15:43 Nithin (ubuntu-insights)[1204]: ubuntu-insights-upload.service: Failed at step NAMESPACE spawning /usr/bin/ubuntu-insights: No such file or directory
Dec 13 11:15:43 Nithin systemd[915]: Failed to start ubuntu-insights-upload.service - "Upload collected and matured platform reports using Ubuntu Insights while respecting consent".
Dec 13 13:12:10 Nithin unknown: WSL (157) ERROR: CheckConnection: getaddrinfo() failed: -5
Dec 13 13:13:29 Nithin unknown: WSL (157) ERROR: CheckConnection: connect() failed: 101
Dec 13 13:22:49 Nithin unknown: WSL (157) ERROR: CheckConnection: connect() failed: 101
===== 16. CHECK RECENT NGINX EVENTS =====
Oct 30 18:07:46 Nithin systemd[1]: Starting nginx.service - A high performance web server and a reverse proxy server...
Oct 30 18:07:46 Nithin systemd[1]: Started nginx.service - A high performance web server and a reverse proxy server.
Oct 30 18:34:16 Nithin systemd[1]: Stopping nginx.service - A high performance web server and a reverse proxy server...
Oct 30 18:34:16 Nithin systemd[1]: nginx.service: Deactivated successfully.
Oct 30 18:34:16 Nithin systemd[1]: Stopped nginx.service - A high performance web server and a reverse proxy server.
-- Boot a287b2f8928b4786a121b955e6634a72 --
Dec 09 17:37:40 Nithin systemd[1]: Starting nginx.service - A high performance web server and a reverse proxy server...
Dec 09 17:37:40 Nithin systemd[1]: Started nginx.service - A high performance web server and a reverse proxy server.
Dec 09 17:42:55 Nithin systemd[1]: Stopping nginx.service - A high performance web server and a reverse proxy server...
Dec 09 17:42:55 Nithin systemd[1]: nginx.service: Deactivated successfully.
Dec 09 17:42:55 Nithin systemd[1]: Stopped nginx.service - A high performance web server and a reverse proxy server.
-- Boot 9777d0f9a6b94161bf8f92c6fd58ca0b --
Dec 13 10:45:25 Nithin systemd[1]: Starting nginx.service - A high performance web server and a reverse proxy server...
Dec 13 10:45:25 Nithin systemd[1]: Started nginx.service - A high performance web server and a reverse proxy server.
Dec 13 13:25:18 Nithin systemd[1]: Stopping nginx.service - A high performance web server and a reverse proxy server...
Dec 13 13:25:18 Nithin systemd[1]: nginx.service: Deactivated successfully.
Dec 13 13:25:18 Nithin systemd[1]: Stopped nginx.service - A high performance web server and a reverse proxy server.
Dec 13 13:25:18 Nithin systemd[1]: Starting nginx.service - A high performance web server and a reverse proxy server...
Dec 13 13:25:18 Nithin systemd[1]: Started nginx.service - A high performance web server and a reverse proxy server.
Dec 13 14:21:04 Nithin systemd[1]: Reloading nginx.service - A high performance web server and a reverse proxy server...
Dec 13 14:21:04 Nithin nginx[20119]: 2026/12/13 14:21:04 [notice] 20119#20119: signal process started
Dec 13 14:21:04 Nithin systemd[1]: Reloaded nginx.service - A high performance web server and a reverse proxy server.
===== 17. CHECK CRON SERVICE =====
● cron.service - Regular background program processing daemon
     Loaded: loaded (/usr/lib/systemd/system/cron.service; enabled; preset: enabled)
     Active: active (running) since Sun 2026-12-13 10:45:25 UTC; 3h 50min ago
 Invocation: 85775bf15dcd49799ab31ea77a62b6e7
       Docs: man:cron(8)
   Main PID: 206 (cron)
      Tasks: 1 (limit: 9326)
     Memory: 7.7M (peak: 10.3M)
        CPU: 6.170s
     CGroup: /system.slice/cron.service
             └─206 /usr/sbin/cron -f -P

Dec 13 14:35:01 Nithin CRON[20904]: (CRON) info (No MTA installed, disc…put)
Dec 13 14:35:01 Nithin CRON[20904]: pam_unix(cron:session): session clo…rish
Dec 13 14:35:01 Nithin CRON[20908]: (harish) CMD (/home/harish/Linux-Se…>&1)
Dec 13 14:35:01 Nithin CRON[20903]: pam_unix(cron:session): session clo…rish
Dec 13 14:36:01 Nithin CRON[21001]: pam_unix(cron:session): session ope…d=0)
Dec 13 14:36:01 Nithin CRON[21000]: pam_unix(cron:session): session ope…d=0)
Dec 13 14:36:01 Nithin CRON[21005]: (harish) CMD (/home/harish/Linux-Se…>&1)
Dec 13 14:36:01 Nithin CRON[21001]: (CRON) info (No MTA installed, disc…put)
Dec 13 14:36:01 Nithin CRON[21001]: pam_unix(cron:session): session clo…rish
Dec 13 14:36:02 Nithin CRON[21000]: pam_unix(cron:session): session clo…rish
Hint: Some lines were ellipsized, use -l to show in full.
===== 18. CHECK BACKUP FILES =====
total 5.1M
-rw-r--r-- 1 harish harish  55K Dec 13 14:25 linux-server-backup-2026-12-13_14-25-47.tar.gz
-rw-rw-r-- 1 harish harish 116K Dec 13 14:30 linux-server-backup-2026-12-13_14-30-01.tar.gz
-rw-rw-r-- 1 harish harish 134K Dec 13 14:31 linux-server-backup-2026-12-13_14-31-01.tar.gz
-rw-rw-r-- 1 harish harish 168K Dec 13 14:32 linux-server-backup-2026-12-13_14-32-01.tar.gz
-rw-rw-r-- 1 harish harish 238K Dec 13 14:33 linux-server-backup-2026-12-13_14-33-02.tar.gz
-rw-rw-r-- 1 harish harish 582K Dec 13 14:34 linux-server-backup-2026-12-13_14-34-01.tar.gz
-rw-rw-r-- 1 harish harish 1.6M Dec 13 14:35 linux-server-backup-2026-12-13_14-35-01.tar.gz
-rw-rw-r-- 1 harish harish 2.3M Dec 13 14:36 linux-server-backup-2026-12-13_14-36-01.tar.gz
===== 19. SAVE PHASE 12 REPORT =====
===== PHASE 12 COMMANDS COMPLETED =====
harish@Nithin:~/Linux-Server-Administration$
harish@Nithin:~/Linux-Server-Administration$
#!/bin/bash

cd ~/Linux-Server-Administration || exit 1

echo "===== 1. FIX BACKUP SCRIPT ====="

cat > scripts/backup.sh <<'EOF'
#!/bin/bash

SOURCE="$HOME/Linux-Server-Administration"
DEST="$SOURCE/backups"
DATE=$(date +"%Y-%m-%d_%H-%M-%S")
BACKUP_FILE="linux-server-backup-$DATE.tar.gz"

mkdir -p "$DEST"

echo "Starting Linux Server backup..."

if tar -czf "$DEST/$BACKUP_FILE" \
    --exclude='Linux-Server-Administration/backups' \
    --exclude='Linux-Server-Administration/.git' \
    --exclude='Linux-Server-Administration/reports/restore-test' \
    -C "$HOME" Linux-Server-Administration; then
    echo "Backup completed successfully!"
    ls -lh "$DEST/$BACKUP_FILE"
else
    echo "Backup failed!"
    exit 1
fi
EOF

chmod +x scripts/backup.sh

echo "===== 2. UPDATE CRON SCHEDULE ====="

TEMP_CRON=$(mktemp)

crontab -l 2>/dev/null | grep -vF '/Linux-Server-Administration/scripts/backup.sh' > "$TEMP_CRON"

# 20:30 UTC = 02:00 IST the next day
echo '30 20 * * * /home/harish/Linux-Server-Administration/scripts/backup.sh >> /home/harish/Linux-Server-Administration/logs/cron-backup.log 2>&1' >> "$TEMP_CRON"

crontab "$TEMP_CRON"
rm -f "$TEMP_CRON"

crontab -l

echo "===== 3. CREATE GITIGNORE ====="

cat > .gitignore <<'EOF'
# Backup archives
backups/

# Private security practice files
security-practice/private/

# Generated storage test data
storage-practice/

# Restored backup copies
reports/restore-test/

# Runtime logs
logs/*.log

# Temporary files
*.tmp
*.swp
EOF

echo "===== 4. CREATE PROJECT README ====="

cat > README.md <<'EOF'
# Linux Server Administration Project

## Project Overview

A hands-on Linux Server Administration project using Ubuntu
on Windows Subsystem for Linux (WSL2).

The project covers Linux commands, user management,
permissions, networking, Nginx web server administration,
process management, storage, backup automation, cron,
security, monitoring and troubleshooting.

## Environment

- Operating System: Ubuntu Linux
- Environment: Windows Subsystem for Linux 2
- Shell: Bash
- Web Server: Nginx
- Version Control: Git and GitHub

## Project Phases

1. Linux environment setup
2. Basic Linux commands and file operations
3. User, group and permission management
4. Linux networking fundamentals
5. Nginx web server configuration
6. Process management
7. Disk management and compression
8. Bash backup automation
9. Cron job scheduling
10. Linux security and firewall inspection
11. System monitoring
12. Linux server troubleshooting
13. GitHub documentation and publishing

## Practical Work

### User and Permission Management
- Created Linux users and groups.
- Practised chmod, chown and directory permissions.
- Configured a shared directory with group permissions.

### Networking
- Practised IP address and routing inspection.
- Used ping, traceroute, dig and ss.
- Tested DNS resolution and network connectivity.

### Nginx Web Server
- Installed and configured Nginx.
- Hosted a website on port 80.
- Configured a second website on port 8082.
- Checked service status and web responses.

### Process and Resource Management
- Practised ps, top, htop and pgrep.
- Inspected CPU and memory information.
- Monitored running services and processes.

### Storage Management
- Practised df, du and lsblk.
- Created ZIP, TAR and GZIP archives.
- Extracted and verified backup archives.

### Backup and Scheduling
- Created a Bash backup script.
- Used tar to create compressed backups.
- Configured cron for scheduled backups.

### Security
- Practised Linux file permissions.
- Inspected users, groups and listening ports.
- Reviewed system logs and service status.

### Monitoring and Troubleshooting
- Monitored CPU, memory, disk and processes.
- Checked Nginx access and error logs.
- Troubleshot DNS, networking and web server responses.

## Important Verification Results

- Nginx service: Active and running.
- Nginx configuration test: Successful.
- Website on port 80: HTTP 200 OK.
- Website on port 8082: HTTP 200 OK.
- DNS resolution: Successful.
- Network connectivity: Verified.
- Backup archives: Created and inspected.

## Project Structure

```text
Linux-Server-Administration/
├── backups/
├── logs/
├── permissions/
├── reports/
├── scripts/
│   ├── backup.sh
│   └── hello.sh
├── security-practice/
│   ├── private/
│   └── public/
├── users/
├── README.md
└── .gitignore
```

Generated archives, private practice files and test data
are excluded from GitHub using .gitignore.

## Important Note

This project was practised in Ubuntu running on WSL2.
It is a learning and administration practice environment,
not a production server deployment.

## Skills Practised

Linux | Ubuntu | Bash Scripting | Shell Commands |
User Management | File Permissions | Networking |
Nginx | Process Management | Disk Management |
Cron | Backup Automation | System Monitoring |
Troubleshooting | Git | GitHub
EOF

echo "===== 5. INITIALIZE GIT ====="

if [ ! -d .git ]; then
    git init
fi

echo "===== 6. ADD PROJECT FILES ====="

git add -A

echo "===== 7. CHECK STAGED FILES ====="

git status

echo "===== 8. CHECK PROJECT DOCUMENTATION ====="

ls -lh README.md .gitignore
echo "===== PHASE 13 PREPARATION COMPLETED ====="
===== 1. FIX BACKUP SCRIPT =====
===== 2. UPDATE CRON SCHEDULE =====

# Each task to run has to be defined through a single line
# indicating with different fields when the task will be run
# and what command to run for the task
#
# To define the time you can provide concrete values for
# minute (m), hour (h), day of month (dom), month (mon),
# and day of week (dow) or use '*' in these fields (for 'any').
#
# Notice that tasks will be started based on the cron's system
# daemon's notion of time and timezones.
#
# Output of the crontab jobs (including errors) is sent through
# email to the user the crontab file belongs to (unless redirected).
#
# For example, you can run a backup of all your user accounts
# at 5 a.m every week with:
# 0 5 * * 1 tar -zcf /var/backups/home.tgz /home/
#
# For more information see the manual pages of crontab(5) and cron(8)
#
# m h  dom mon dow   command
* * * * * /home/harish/positional_parameter/cron/ping1.sh >> /home/harish/positional_parameter/cron/output.txt
30 20 * * * /home/harish/Linux-Server-Administration/scripts/backup.sh >> /home/harish/Linux-Server-Administration/logs/cron-backup.log 2>&1
===== 3. CREATE GITIGNORE =====
===== 4. CREATE PROJECT README =====
===== 5. INITIALIZE GIT =====
hint: Using 'master' as the name for the initial branch. This default branch name
hint: will change to "main" in Git 3.0. To configure the initial branch name
hint: to use in all of your new repositories, which will suppress this warning,
hint: call:
hint:
hint:   git config --global init.defaultBranch <name>
hint:
hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
hint: 'development'. The just-created branch can be renamed via this command:
hint:
hint:   git branch -m <name>
hint:
hint: Disable this message with "git config set advice.defaultBranchName false"
Initialized empty Git repository in /home/harish/Linux-Server-Administration/.git/
===== 6. ADD PROJECT FILES =====
===== 7. CHECK STAGED FILES =====
On branch master

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   .gitignore
        new file:   README.md
        new file:   file1-backup.txt
        new file:   file1.txt
        new file:   reports/phase-10-security-firewall.txt
        new file:   reports/phase-11-system-monitoring.txt
        new file:   reports/phase-12-troubleshooting.txt
        new file:   reports/phase-7-disk-management.txt
        new file:   reports/phase-8-backup-automation.txt
        new file:   scripts/backup.sh
        new file:   scripts/hello.sh
        new file:   security-practice/public/info.txt
        new file:   server-info.txt
        new file:   users/rahul.txt

===== 8. CHECK PROJECT DOCUMENTATION =====
-rw-r--r-- 1 harish harish  244 Dec 13 14:39 .gitignore
-rw-r--r-- 1 harish harish 3.4K Dec 13 14:39 README.md
===== PHASE 13 PREPARATION COMPLETED =====
harish@Nithin:~/Linux-Server-Administration$
