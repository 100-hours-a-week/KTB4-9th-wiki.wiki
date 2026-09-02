<h1>Frontend 배포 방식 선정</h1>
<h2>결론</h2>
<p>초기 V1에서는 React 기반 CSR SPA로 개발하고, AWS를 사용한다면 <strong>S3 + CloudFront</strong> 방식으로 배포한다.</p>
<ul>
<li>CSR 애플리케이션은 정적 파일로 빌드할 수 있어 별도의 프론트 서버가 필요하지 않다.</li>
<li>EC2 컨테이너보다 비용과 운영 부담이 낮다.</li>
<li>GCP를 선택할 경우에는 Cloud Storage + CDN 방식은 앞단에 Load balancer를 둬야되기 때문에 비용이 더 많이 든다</li>
</ul>
<blockquote>
<p>예측값이기 때문에 실제 배포 후 비용과 트래픽을 지속적으로 확인하면 수정한다</p>
</blockquote>
<hr>
<h2>배경(상황)</h2>
<p>현재 프론트엔드는 React 사용을 고려하고 있으며, 렌더링 방식은 CSR 기반 SPA로 가정한다. 백엔드는 Spring Boot REST API로 구성하며, 현재 서비스 특성상 SSR은 필요하지 않다고 판단한다.</p>
<p>코딩테스트 서비스는 코드 입력, 실행, 결과 확인, 힌트 요청, 코드 수정 등 사용자 상호작용과 개인화된 화면이 많다. SEO을 통한 서비스 유입을 크게 고려하지 않아도 된다고 판단했다. 초기에는 부트캠프 수강생과 제휴 사용자를 중심으로 서비스를 제공할 예정이기 때문</p>
<h3>초기 예상 규모</h3>

항목 | 예상
-- | --
MAU | 300명
DAU | 150명
사용자 1인당 일 접속 | 5회
월 접속 횟수 | 약 22,500회
Peak RPS | 15~20


<pre><code># 우리의 서비스가 주로 이용되지 않는 시간인
#새벽 시간을 제외한 12시간 기준

1500 / 43,200 = 0.0347
</code></pre>
<h4>선택지</h4>
<ol>
<li>AWS Lambda를 이용한 Serverless 채점</li>
<li>Judge0와 같은 오픈소스 채점 서버 엔진 사용</li>
<li>자체 채점 서버 개발</li>
</ol>
<h3>AWS Lambda</h3>
<p>제출 코드를 Lambda 함수에서 컴파일하고 실행하는 방식이다.</p>
<h4>장점</h4>
<ul>
<li>요청이 없을 때 실행 비용이 발생하지 않는다.</li>
<li>서버 운영 부담이 낮다.</li>
<li>요청 증가에 따라 자동으로 확장된다.</li>
</ul>
<h4>단점</h4>
<ul>
<li>메모리와 CPU가 함수 설정 단위로 할당된다.</li>
<li>요청마다 Lambda 자체의 메모리 설정을 동적으로 변경할 수 없다.</li>
<li>CPU 자원이 메모리 설정에 비례해 할당되므로 동일한 CPU 조건을 유지하기 어렵다.</li>
<li>일반 Lambda 실행 환경은 최소 권한으로 실행되므로 <code>cgroups</code>나 <code>isolate</code> 같은 샌드박스 제어에 적합하지 않다.</li>
<li>사용자 제출별 엄격한 CPU 및 메모리 격리를 구현하기 어렵다.</li>
<li>여러 메모리 크기의 함수를 따로 만들면 함수 및 배포 관리가 복잡해진다.</li>
<li>언어 런타임과 컴파일러 이미지가 무거워 콜드 스타트 문제가 발생할 수 있다.</li>
<li>실행 환경의 성능 차이로 시간 제한 판정이 흔들릴 가능성이 있다.</li>
</ul>
<h3>자체 채점 서버 개발</h3>
<ul>
<li>시간이 너무 오래 걸린다
<ul>
<li>오픈소스에 비해 안정성이 매우 떨어진다</li>
</ul>
</li>
</ul>
<h3>오픈소스 활용</h3>
<ul>
<li>judge0
<ul>
<li><a href="https://github.com/QingdaoU/OnlineJudge">https://github.com/QingdaoU/OnlineJudge</a></li>
<li>REST API 방식의 채점 서버 오픈소스</li>
<li>REST API 형식으로 코드를 보내면 작성한 언어에 맞춰 샌드박스를 띄워 채점을 진행한다.</li>
<li>Docker로 격리된 환경을 제공한다</li>
</ul>
</li>
<li>QingdaoU/OnlineJudge
<ul>
<li><a href="https://github.com/QingdaoU/OnlineJudge">https://github.com/QingdaoU/OnlineJudge</a></li>
<li>백준처럼 문제 풀이, 유저 관리, 채점 기능이 모두 포함된 코딩테스트 플랫폼</li>
<li>채점서버보단 실제 코딩테스트 플랫폼 오픈소스 느낌</li>
</ul>
</li>
</ul>
<h3>채점 서버 동작 방식</h3>
<ul>
<li>
<p>해당 오픈소스는 docker를 이용해서 띄우는 방식인데</p>
<pre><code>Server : Judge API 서버
Worker : 코드 컴파일, 실행 담당
db     : PostgreSQL
redis  : 작업 큐
</code></pre>
<ul>
<li>이렇게 총 4가지의 구성요소가 있음</li>
</ul>
</li>
<li>
<p>Server</p>
<ul>
<li>backend 서버인 Spring Boot가 호출하는 HTTP API를 Server가 담당</li>
</ul>
</li>
<li>
<p>Redis</p>
<ul>
<li>작업 대기열로 최대 실행을 대기할 수 있는 제출 수는 기본값이 100개이다</li>
</ul>
</li>
<li>
<p>Worker</p>
<ul>
<li>실제 채점을 하는 실행기로 redis에 있는 제출 작업을 가지고 와서 처리한다</li>
</ul>
<pre><code>1. 소스코드 파일 생성
2. isolate 샌드박스 생성
3. 컴파일
4. 프로그램 실행
5. 시간, 메모리 출력 측정
6. postgreSQL에 결과 저장
</code></pre>
</li>
<li>
<p>DB</p>
<ul>
<li>postgreSQL
<ul>
<li>제출한 소스코드</li>
<li>언어 및 컴파일 설정</li>
<li>제출 상태</li>
<li>실행 결과</li>
<li>실행 시간, 메모리 등</li>
</ul>
</li>
</ul>
</li>
</ul>
<h3>정리</h3>
<p>worker 1개 제한</p>
<p>일일 채점 요청 1,500건이 12시간 동안 균등하게 발생한다고 가정하면 평균 요청량은 약 0.0347건/초</p>
<p>worker 1개가 최대 3초의 채점 시간을 가지기 때문에</p>
<pre><code>0.0347건/초 × 3초
= 약 10.4%
</code></pre>
<p>동시 요청이 거의 없다는 가정하에 충분하다</p>
<ul>
<li>문제 채점에는 1회 채점 당 CPU 1코어가 풀로 필요하기 때문에 1코어 + api용 1코어로 계산하여
<ul>
<li>최소 2코어 cpu 인스턴스가 필요하여서</li>
<li>프리티어에서 빌릴 수 있는 인스턴스 vCPU 최대값이 2이기 때문에</li>
<li><code>채점서버는 단일 인스턴스에 배포해야한다는 결론을 내렸다.</code></li>
</ul>
</li>
</ul>
<h3>Database</h3>
<h4>결론</h4>
<blockquote>
<p>Backend Server용 DB는 하나의 인스턴스에 함께 배포하는 방식</p>
</blockquote>
<p>RDS를 사용해야될 정도로 고가용성이 필요하거나 운영 부담을 느낄 일이 없다고 판단</p>
<ul>
<li>왜냐면 우리 서비스 특성상 문제를 만드는 일정이 따로 있기 때문에 스케줄러처럼 하루에 언제, 몇 문제 이런식으로 만들어낸다</li>
<li>그럼 사실 문제를 만들어 낼 때 db에도 저장하고 따로 sql 같은 파일로 만들어서 버저닝을 해서 따로 로컬이나 s3에 저장을 해도 된다</li>
<li>나중에 db 안에 저장된 문제가 날라가더라도 다시 데이터를 넣을 수 있기 때문에</li>
</ul>
<!-- notionvc: 47b1624e-e82a-48a7-b0ce-b6cecf305488 -->