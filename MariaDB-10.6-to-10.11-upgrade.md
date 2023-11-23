# MariaDB 10.6 -> 10.11 upgrade

> MariaDB 버전 선택은 CentOS 7, Rocky Linux 8 이상에서 지원됩니다.


- 공식 가이드) https://mariadb.com/kb/en/upgrading-from-mariadb-10-6-to-mariadb-10-11/


```sh
# 기존 MariaDB 10.6 저장소 삭제
#   CentOS 7 에서 stack v1.4.0 (2023-11-23) 이전 버전으로 설치한 경우만 해당.
rm /etc/yum.repos.d/MariaDB.repo

# MariaDB 저장소 버전 지정
curl -LsS https://r.mariadb.com/downloads/mariadb_repo_setup | sudo bash -s -- --mariadb-server-version="mariadb-10.11"

# 사용 가능한 꾸러미(Available Packages) 에서 10.11 버전이 가능한지 확인
yum info MariaDB-server

# MariaDB 10.6 삭제
systemctl stop mariadb
yum remove MariaDB-server MariaDB-client MariaDB-common MariaDB-compat MariaDB-shared

# MariaDB 10.11 설치
yum install MariaDB-server MariaDB-client MariaDB-common MariaDB-compat MariaDB-shared

# MariaDB 시작
systemctl enable --now mariadb ; systemctl status mariadb

# 데이터베이스 업그레이드
mariadb-upgrade
```


---

### 참고) 기존 버전을 삭제하지 않고 update 시 오류 가능성 있음

```sh
yum update MariaDB-server MariaDB-client MariaDB-common MariaDB-compat MariaDB-shared


	A MySQL or MariaDB server package (MariaDB-server-10.6.15-1.el8.x86_64) is installed.

	Upgrading directly from MySQL 10.6 to MariaDB 10.11 may not
	be safe in all cases.  A manual dump and restore using mysqldump is
	recommended.  It is important to review the MariaDB manual's Upgrading
	section for version-specific incompatibilities.

	A manual upgrade is required.

	...

	오류: %prein(MariaDB-server-10.11.6-1.el8.x86_64) scriptlet failed, exit status 1
```


### 이력

- 23.11.23 최초 작성.  기존 시스템 업그레이드시 특이사항 없었음.
