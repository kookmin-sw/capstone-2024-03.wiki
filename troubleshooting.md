> 최신 내용은 https://minwook-shin.github.io/capstone-2024-03-web/docs/getting-started/ 에서 관리되고 있습니다.

* [0] probably another instance of uWSGI is running on the same address (0.0.0.0:80). 

or

* [0] bind(): Address already in use [core/socket.c line 769]

> lsof -i -P -n | grep uwsgi

> kill -9 {pid}


* input issue

<img width="409" alt="스크린샷 2024-03-21 오후 5 56 05" src="https://github.com/kookmin-sw/capstone-2024-03/assets/12551635/0825b6b9-9884-4927-9727-5454289971da">


* ADB 가 시작되지 않을 때

> ~/adb/platform-tools/adb start-server