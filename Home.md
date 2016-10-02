# php79 stack 개발 위키

### yum 업데이트시 주의사항

- TODO: apache-to-nobody.sh


### 개발시 참고자료

- Bash Shell Script - https://www.gitbook.com/book/mug896/shell-script/details

- Windows 환경에서 개발시, sh 파일에 실행 권한 부여하기
 - `git update-index --chmod=+x apache-to-nobody.sh`
 - http://blog.lesc.se/2011/11/how-to-change-file-premissions-in-git.html


### TODO: v2.0

- 컨테이너 기반 가상화(Docker) 고려

- [php fpm pool 분리](php-fpm-pool-split)

- 로그/세션 등의 기본 디렉토리도 별도 정의 필요.
 - https://github.com/php79/stack/issues/6 
 - https://github.com/php79/stack/issues/12

- 지원 범위를 간소화시킴
 - PHP 5.6 이상만 지원 고민
 - public 디렉토리와 웹에서 접근할 수 없는 디렉토리가 분리되지 않은 솔루션들 자동 설치 제외 고민
  - 그러나 phpMyAdmin 은 필요함.

