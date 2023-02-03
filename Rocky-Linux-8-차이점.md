### CentOS 7 vs Rocky 8 차이점


#### OS 기본 설정

- OS 확인

```
# cat /etc/rocky-release
Rocky Linux release 8.7 (Green Obsidian)
```

- systemctl 동일.   $OS 대신 $SYSTEMCTL 로 변수로 service 와 구분 처리.

- timedatectl 동일.

- 표준 시간 동기화 : ntp -> chrony
  - RHEL 8 부터 ntp 미지원, 
  - https://access.redhat.com/documentation/ko-kr/red_hat_enterprise_linux/8/html/configuring_basic_system_settings/proc_migrating-to-chrony_using-chrony-to-configure-ntp
  - 기본 설치되어 있으나, 비활성화 상태.  활성화 필요.

```
# systemctl status chronyd
● chronyd.service - NTP client/server
   Loaded: loaded (/usr/lib/systemd/system/chronyd.service; disabled; vendor preset: enabled)
   Active: inactive (dead)
     Docs: man:chronyd(8)
           man:chrony.conf(5)
```

- 패키지 관리자 : yum 명령어가 dnf 로 링크되어 있으므로 일단 yum 유지.

```
# ll /usr/bin/yum 
lrwxrwxrwx. 1 root root 5 10월  1 14:41 /usr/bin/yum -> dnf-3
```


- glibc-gconv-extra 필수
  - 8.7 은 기본 설치 확인.  
  - 미설치된 경우, `iconv -l | grep -i kr` 명령으로 확인해보면 `EUC-KR` 등 한글이 지원안되어 PHP iconv 사용 등에서 한글이 깨지는 현상 발생.
  - 오류 발생시 원인을 찾기 어려우므로 기본 init.sh 에서 설치시 포함하도록 함.


#### PHP

- AppStream 에서는 7.2 ~ 8.0 만 지원

```
# dnf module list php
Rocky Linux 8 - AppStream
Name                              Stream                                Profiles                                                Summary                                            
php                               7.2 [d]                               common [d], devel, minimal                              PHP scripting language                             
php                               7.3                                   common [d], devel, minimal                              PHP scripting language                             
php                               7.4                                   common [d], devel, minimal                              PHP scripting language                             
php                               8.0                                   common [d], devel, minimal                              PHP scripting language   
```

- [ ] PHP 미설치 지원 필요. https://github.com/php79/stack/issues/61


- PHP 5.6 이상 지원으로 변경.  `PHP 5.3-8.2` -> PHP 5.6-8.2`
  - PHP 5.3 등 컴파일 설치는 더 이상 어려우므로 제외.


- PHP 5.6 이상 지원으로 변경.  ioncube-loader-install.sh
  - `설치할 PHP 버전을 입력하세요.  53, 54, 55, 56, 70, 71(현재 미지원)`


- Rocky 8 에서 PHP 5.6, 7.0 php-fpm.d/www.conf 설정 차이


```
# grep -P '^listen =|^security' /etc/opt/remi/php70/php-fpm.d/www.conf
listen = /var/opt/remi/php70/run/php-fpm/www.sock
;security.limit_extensions = .php .php3 .php4 .php5 .php7
```



#### Nginx

- AppStream 에서는 1.20 지원. 최신 1.22 미지원.

```
# dnf module list nginx
Rocky Linux 8 - AppStream
Name                                    Stream                                        Profiles                                     Summary                                         
nginx                                   1.14 [d][e]                                   common [d]                                   nginx webserver                                 
nginx                                   1.16                                          common [d]                                   nginx webserver                                 
nginx                                   1.18                                          common [d]                                   nginx webserver                                 
nginx                                   1.20                                          common [d]                                   nginx webserver    
```

- centos8/rhel8 동일하나, nginx-release 패키지가 없어졌음.

- 공식 가이드 참고하여 nginx.repo 생성하도록 함.
  - http://nginx.org/en/linux_packages.html#RHEL  


#### MariaDB

- AppStream 에서는 10.6 LTS 미지원

```
# dnf module list mariadb
Rocky Linux 8 - AppStream
Name                                   Stream                                 Profiles                                                 Summary                                     
mariadb                                10.3 [d]                               client, galera, server [d]                               MariaDB Module                              
mariadb                                10.5                                   client, galera, server [d]                               MariaDB Module                              

힌트 : [d] efault, [e] nabled, [x] disabled, [i] stalled
```

- rocky 저장소 없음. 
  - https://downloads.mariadb.com/MariaDB/mariadb_repo_setup 분석

```
# We accept setting os-type to centos or rocky, but we normalize it to 'rhel'
case ${os_type} in
  centos|rocky*) os_type='rhel' ;;
esac

8*) os_version=8 ; extra_options="module_hotfixes = 1" ;;
```

```
# curl -LsS https://r.mariadb.com/downloads/mariadb_repo_setup | sudo bash
# [info] Checking for script prerequisites.
# [info] MariaDB Server version 10.10 is valid
# [info] Repository file successfully written to /etc/yum.repos.d/mariadb.repo
# [info] Adding trusted package signing keys...
/etc/pki/rpm-gpg ~/stack
~/stack
# [info] Successfully added trusted package signing keys
# [info] Cleaning package cache...
```

- https://mariadb.com/downloads/ 에서도 RHEL 8 (RockyLinux 8) 로 같은 OS로 간주하는 것 확인.
  - rhel8 사용 : http://yum.mariadb.org/10.6/rhel8-amd64


- 기존 저장소를 직접 만드는 방법대신, 공식 저장소로 10.6 사용하도록 처리.
  - https://mariadb.com/kb/en/mariadb-package-repository-setup-and-usage/

```sh
curl -LsS https://r.mariadb.com/downloads/mariadb_repo_setup | sudo bash -s -- --mariadb-server-version="mariadb-10.6"
```


#### Let's Encrypt

- 최초) https://dl.eff.org/certbot-auto 소스를 /usr/bin/ 아래로 다운로드하여 사용.
- 2021.01 CentOS 7 에서 업데이트 중단으로.   1.10.1 버전으로 고정.
  - https://github.com/php79/stack/issues/83
  - wget https://raw.githubusercontent.com/certbot/certbot/1.10.x/certbot-auto

- Rocky 8 EPEL 에서 certbot 1.22 지원

```
# yum info certbot  
소스         : certbot-1.22.0-1.el8.src.rpm
레포지터리   : epel
```

```
# yum install certbot

# rpm -ql certbot
# ll /usr/bin/certbot /usr/bin/letsencrypt 
lrwxrwxrwx. 1 root root 18 12월 12  2021 /usr/bin/certbot -> /usr/bin/certbot-3
lrwxrwxrwx. 1 root root 16 12월 12  2021 /usr/bin/letsencrypt -> /usr/bin/certbot

# rpm -ql python3-certbot
/usr/bin/certbot-3

# certbot --version
certbot 1.22.0

## 기존 certbot-auto 명령 호환용 링크 생성
# ln -s /usr/bin/certbot-3 /usr/bin/certbot-auto
```


