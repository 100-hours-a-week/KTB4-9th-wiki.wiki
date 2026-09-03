## 1. Docker compose 구성

메인 EC2에 4가지 컨테이너를
- Spring Boot
- FastAPI
- PostgreSQL
- ChromaDB
활용해서 배포하기 때문에 모든 컨테이너를 실행하는데 있어서 하나씩 실행하는 것은 관리 측면에서 병목 현상이라고 판단하여 한번에 관리하기 용이한 docker compose를 사용하기로 했다.

## 2. Volume 구성

PostgreSQL와 ChromaDB를 호스트에 볼륨 마운트합니다.

앞선 계산([[AWS|AWS]])
에서 충분히 기본 제공되는 30GB 안에서 처리할 수 있다고 판단해서 호스트에 마운트합ㄴ디ㅏ.

## 3. restart 정책



## 4. 이미지 태그 정책

스타트업 특성상 배포 및 롤백이 많을 것으로 예상하여 latest태그를 최대한 지양한다.
