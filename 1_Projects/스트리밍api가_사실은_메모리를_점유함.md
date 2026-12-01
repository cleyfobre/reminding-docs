# "스트리밍인 줄 알았는데 아니었다" — JVM 힙을 재서 확인한 기록

> 한 줄 요약: 스트리밍처럼 보이던 코드가 실제로는 조회 결과 전체를 메모리에 올리고 있었다.
> 힙을 직접 재서 확인했고, 수정 후 요청 하나가 붙잡는 메모리가 약 145MB에서 0.6MB로 줄었다.

환경: Spring Boot, jOOQ, MySQL Connector/J, G1 GC

## 1. 배경

대용량 데이터를 내려받는 API가 있었다.

- 서버에서 파일을 만들지 않는다. 조회 결과를 JSON으로 한 줄씩(NDJSON) 내려보내고, 화면이 파일로 만든다.
- 코드는 jOOQ의 `fetchLazy()`와 Spring의 `StreamingResponseBody`를 쓰고 있어서, 한 행씩 읽어 한 행씩 보내는 것처럼 보였다.

```java
// 수정 전
public <R extends Record, D> StreamingResponseBody export(
    ResultQuery<R> query, Function<R, D> mapper) {

    return out -> {
        try (Cursor<R> cursor = query.fetchLazy()) {
            cursor.forEach(record -> {
                D dto = mapper.apply(record);
                out.write((objectMapper.writeValueAsString(dto) + "\n").getBytes());
                out.flush();
            });
        }
    };
}
```

## 2. 의심: 정말 한 행씩 읽고 있나?

`fetchLazy()`는 jOOQ 계층의 이야기다. 그 아래 JDBC 드라이버는 따로 동작한다.

```
DB ──(결과 전송)──▶ JDBC 드라이버 ──(한 행씩)──▶ jOOQ ──▶ JSON 출력
```

- MySQL Connector/J는 fetch size 설정이 없으면 **결과 전체를 먼저 자기 메모리에 받는다.**
- 프로젝트에는 `fetchSize`, `useCursorFetch` 설정이 어디에도 없었다.
- jOOQ 디버그 로그의 `Fetched row(s): 5 (or more)`는 jOOQ가 lazy 하다는 뜻일 뿐, 드라이버 동작은 보여 주지 않는다.

여기까지는 설정과 라이브러리 동작에 근거한 **추정**이었다. 그래서 직접 확인했다.

## 3. 확인 1: DB에서 보기

API를 호출해 응답이 내려오는 동안 DB에서 실행했다.

```sql
SHOW FULL PROCESSLIST;
```

| 관찰 | 의미 |
|---|---|
| 응답은 계속 내려오는데 해당 연결은 `Sleep` | DB는 이미 결과를 다 보냈다. 드라이버가 전부 들고 있다 |
| `Sending to client` 상태로 남아 있음 | 진짜 스트리밍 |

결과는 `Sleep`이었다. 전체 버퍼링이 확인됐다.

## 4. 확인 2: 힙을 직접 재기 (핵심)

### 측정 방법

컨테이너 안의 JDK 도구로, **다운로드가 진행 중일 때 GC를 돌린 직후의 힙**을 본다.

```bash
docker exec <컨테이너> sh -c 'P=$(pgrep java); jcmd $P GC.run >/dev/null; jcmd $P GC.heap_info'
```

출력에서 볼 것은 첫 줄과 둘째 줄이다.

```
garbage-first heap   total 270336K, used 84700K      ← total, used
 region size 1024K, 4 young (4096K), 0 survivors     ← young
Metaspace ...                                        ← 무시
```

| 값 | 의미 |
|---|---|
| `used` | 힙 사용량 |
| `young` | 방금 만들어진 객체. 대부분 곧 버려진다 |
| `used − young` | GC를 거치고도 남아 있는 것. **실제로 붙잡고 있는 메모리** |
| `total` | JVM이 OS에서 확보해 둔 힙 크기 |

GC를 먼저 돌리는 이유: 그냥 보면 이미 버려진 객체가 섞여 차이가 흐려진다.

### 결과: 수정 전 (전체 버퍼링)

| 시점 | used | young | used − young | total |
|---|---|---|---|---|
| 다운로드 전 | 84,700K | 4,096K | 80,604K | 270,336K |
| 다운로드 중 (1) | 323,034K | 94,208K | **228,826K** | 388,096K |
| 다운로드 중 (2) | 329,730K | 101,376K | **228,354K** | 575,488K |
| 다운로드 후 | 80,728K | 1,024K | 79,704K | 273,408K |

### 결과: 수정 후 (스트리밍)

| 시점 | used | young | used − young | total |
|---|---|---|---|---|
| 다운로드 전 | 87,146K | 1,024K | 86,122K | 293,888K |
| 다운로드 중 (1) | 199,359K | 112,640K | **86,719K** | 293,888K |
| 다운로드 중 (2) | 215,746K | 129,024K | **86,722K** | 293,888K |
| 다운로드 후 | 87,167K | 1,024K | 86,143K | 293,888K |

### 비교

| 항목 | 수정 전 | 수정 후 |
|---|---|---|
| 다운로드 중 붙잡힌 메모리 증가 | 약 +145MB | 약 +0.6MB |
| 확보된 힙(total) | 264MB → 562MB로 확장 | 287MB 그대로 |
| 다운로드 중 young | 94~101MB | 110~126MB |

같은 요청을 같은 서버에서 수정 전후로 한 번씩 측정했다.

### 여기서 배운 것

- **`used`만 보면 속는다.** 수정 후에도 `used`는 200MB 넘게 올라갔다. 하지만 그건 전부 `young`이었다.
- **`young`은 변경과 무관하다.** 행을 DTO와 JSON 문자열로 바꾸는 작업은 그대로이므로 임시 객체는 여전히 생긴다. 다운로드가 끝나면 어느 쪽이든 비워진다.
- **차이는 `used − young`과 `total`에서 나온다.** 수정 전에는 조회 결과 전체(145MB)가 다운로드 내내 살아 있었고, JVM이 힙을 두 배로 늘렸다.
- **같은 조건을 두 번씩 재면 믿을 만해진다.** 수정 전 두 측정값(228,826K / 228,354K), 수정 후 두 측정값(86,719K / 86,722K)이 각각 거의 일치했다.

### 강제 GC 없이 쟀을 때 본 현상

수정 전 코드가 돌던 서버에서 `GC.heap_info`만으로 쟀더니, 다운로드가 끝난 뒤에도 `used − young`이 123MB에서 270MB로 올라간 채 유지됐다.

- 누수가 아니라고 판단했다. 다운로드 내내 살아 있던 객체가 old 영역으로 넘어갔고, 끝난 뒤 쓰레기가 됐지만 아직 회수되지 않은 것이다.
- G1은 old 영역 사용량이 힙의 일정 비율(기본 약 45%)을 넘어야 old 정리를 시작한다. 힙 최대 3GB에서 270MB는 치울 이유가 없는 수준이다.
- 강제 GC로 확정하지는 않았다. 추정이다.

## 5. 코드 수정

```java
@Service
@RequiredArgsConstructor
public class NdjsonExporter {

    private static final int FLUSH_INTERVAL = 500;

    private final ObjectMapper objectMapper;
    private final PlatformTransactionManager transactionManager;

    public <R extends Record, D> StreamingResponseBody export(
        ResultQuery<R> query, Function<R, D> mapper) {

        return out -> {
            TransactionTemplate readOnlyTx = new TransactionTemplate(transactionManager);
            readOnlyTx.setReadOnly(true);

            try {
                readOnlyTx.executeWithoutResult(status -> {
                    try (Cursor<R> cursor = query.fetchSize(Integer.MIN_VALUE).fetchLazy()) {
                        int count = 0;
                        for (R record : cursor) {
                            D dto = mapper.apply(record);
                            out.write((objectMapper.writeValueAsString(dto) + "\n")
                                .getBytes(StandardCharsets.UTF_8));
                            if (++count % FLUSH_INTERVAL == 0) {
                                out.flush();
                            }
                        }
                        out.flush();
                    } catch (IOException e) {
                        throw new UncheckedIOException(e);
                    }
                });
            } catch (UncheckedIOException e) {
                throw e.getCause();
            }
        };
    }
}
```

### 무엇을, 왜

| 무엇을 | 어떻게 | 왜 |
|---|---|---|
| fetch size 지정 | `query.fetchSize(Integer.MIN_VALUE)` | MySQL 드라이버가 한 행씩 받게 하는 신호. 이게 없으면 전체를 메모리에 올린다 |
| 읽기 전용 트랜잭션 | 응답을 쓰는 시점에 `TransactionTemplate(readOnly)`을 연다 | 아래 "라우팅 문제" 참고 |
| flush 간격 | 행마다 → 500행마다 | 1,200행 기준 flush 1,200회 → 3회 |
| 중복 제거 | 같은 코드가 반복되던 메서드들을 하나로 통합 | 한 곳만 고치면 모든 내보내기 API에 적용된다 |
| 인코딩 명시 | `getBytes(StandardCharsets.UTF_8)` | 시스템 기본값에 의존하지 않도록 |

### 라우팅 문제: readOnly인데 writer로 가고 있었다

읽기 전용 트랜잭션이면 읽기 복제본을 고르도록 데이터소스를 나눠 둔 프로젝트였다.

```java
public class ReadWriteRoutingDataSource extends AbstractRoutingDataSource {
    @Override
    protected Object determineCurrentLookupKey() {
        boolean readOnly = TransactionSynchronizationManager.isCurrentTransactionReadOnly();
        return readOnly ? "reader" : "writer";
    }
}
```

서비스 메서드에는 `@Transactional(readOnly = true)`가 붙어 있었다. 그런데 실제로는 writer로 갔다.

```java
@Transactional(readOnly = true)
public StreamingResponseBody exportOrders(SearchCondition condition) {
    ResultQuery<Record> query = orderRepository.buildExportQuery(condition);  // 쿼리를 "만들기만" 한다
    return exporter.export(query, r -> r.into(OrderExportDto.class));         // 람다를 "반환만" 한다
}   // ← 여기서 트랜잭션이 끝난다. 쿼리는 아직 실행되지 않았다
```

- 서비스 메서드는 람다를 반환만 한다. 이 시점에 쿼리는 실행되지 않는다.
- 트랜잭션은 메서드가 반환되면서 끝난다.
- 쿼리는 그 뒤, 응답을 쓰는 스레드에서 실행된다. 이때는 트랜잭션이 없으므로 읽기 전용 표시도 없다.

그래서 람다 안에서 트랜잭션을 다시 열었다. 주입받는 `PlatformTransactionManager`는 `@Transactional`이 쓰는 것과 같은 빈이라, 프로젝트의 라우팅 설정을 그대로 탄다.

**검증:**

- 가짜 writer/reader를 라우팅 데이터소스에 연결한 테스트에서, 트랜잭션 밖 쿼리는 writer로, 수정된 메서드는 reader로 갔다. 드라이버에 `Integer.MIN_VALUE`가 전달되는 것도 확인했다.
- DB 성능 모니터링 도구로 인스턴스별 실행 쿼리를 보니, 수정 전에는 내보내기 쿼리가 writer에서만 실행되고 있었다. 같은 화면의 목록 조회(`LIMIT` 있음)는 reader에서 실행되고 있었다.

### 스트리밍과 라우팅을 함께 넣은 이유

스트리밍을 켜면 쿼리가 다운로드가 끝날 때까지 DB에서 열려 있다. 이 상태로 writer에 붙어 있으면 쓰기 인스턴스에 긴 읽기가 유지된다. 그래서 둘을 묶었다.

## 6. 스트리밍의 대가

메모리를 아끼는 대신 치르는 것들이다.

| 항목 | 내용 |
|---|---|
| 연결 점유 | 다운로드가 끝날 때까지 DB 연결 하나를 잡는다 |
| 읽기 스냅샷 | 조회가 끝날 때까지 예전 버전 데이터를 DB가 지우지 못한다. 수십 초는 괜찮고 몇 시간이면 부담 |
| 메타데이터 잠금 | 조회 중인 테이블의 `ALTER TABLE`이 대기한다. 대기 중인 `ALTER` 뒤의 쿼리도 밀린다 |
| 취소 시 | 사용자가 중간에 끊으면 드라이버가 남은 행을 다 읽어 버린 뒤 연결을 반납한다 |

### 잠금에 대한 오해

"쿼리가 20초 열려 있으면 테이블을 20초 잠그는 것 아닌가?" → 아니다.

- InnoDB의 일반 `SELECT`는 행 잠금도 테이블 잠금도 잡지 않는다. 조회 시작 시점의 스냅샷을 읽는다(MVCC).
- 다른 요청의 `INSERT` / `UPDATE` / `DELETE`는 기다리지 않는다.
- 막히는 것은 테이블 구조 변경(`ALTER TABLE`)뿐이다.
- 확인 방법: 스트리밍 중에 `SELECT * FROM performance_schema.data_locks;`가 비어 있는지 본다. (직접 확인하지는 않았다)

## 7. 이 수정으로 해결되지 않는 것

**속도는 거의 그대로다.** 메모리 문제와 속도 문제는 원인이 달랐다.

이 API가 12~28초 걸린 원인은 따로 있었다.

- 같은 조건의 요청이 0.9초일 때도, 24초일 때도 있었다. 쿼리가 항상 느린 게 아니라 DB 캐시가 비어 있을 때만 느렸다.
- DB는 사용량에 따라 용량이 자동으로 줄어드는 서버리스 구성이었다. 느린 요청은 용량이 낮은 상태에서 디스크 읽기가 급증한 순간과 일치했다.
- 매번 1년 치 전체를 조회하고 있었다.

약 50MB짜리 응답도 캐시가 데워진 상태에서는 0.9초 만에 첫 바이트가 나갔다. 즉 전체 버퍼링에 드는 시간은 1초 미만이었고, 지연의 원인이 아니었다.

## 8. 확인 방법 모음

**힙 (Docker)**

```bash
docker exec <컨테이너> sh -c 'P=$(pgrep java); jcmd $P GC.run >/dev/null; jcmd $P GC.heap_info'
```

**힙 (ECS Exec)** — `$`가 들어간 표현이 깨지기 쉬워 `jcmd 0`(모든 자바 프로세스)을 쓴다.

```bash
aws ecs execute-command --cluster <클러스터> --container <컨테이너> --interactive \
  --task <태스크ARN> --command "jcmd 0 GC.heap_info"
```

**무엇이 메모리를 차지하는지**

```bash
docker exec <컨테이너> sh -c 'jcmd $(pgrep java) GC.class_histogram | head -15'
```

**스트리밍 여부** — 응답이 내려오는 동안 DB에서

```sql
SHOW FULL PROCESSLIST;   -- Sleep 이면 버퍼링, Sending to client 면 스트리밍
```

**측정 요령**

- 다운로드가 금방 끝나면 잴 틈이 없다. `curl --limit-rate 1M`이나 브라우저 개발자 도구의 속도 제한으로 늘린다.
- 결과가 충분히 커야 한다. 수백 행이면 차이가 잡음에 묻힌다.
- `docker stats`는 쓸모없다. JVM은 확보한 메모리를 OS에 잘 돌려주지 않는다.
- `GC.run`은 앱을 순간 멈춘다. 운영에서는 꼭 필요할 때만 쓴다.
- curl이 너무 빨리 끝나면 응답 코드부터 본다. (`-w "%{http_code} %{size_download}"`)

## 9. 인사이트

1. **API 이름이 동작을 보장하지 않는다.** `fetchLazy`, `StreamingResponseBody`를 쓴다고 스트리밍이 되는 게 아니다. 계층마다 따로 확인해야 한다.
2. **로그는 그 로그를 찍은 계층만 보여 준다.** jOOQ 로그로는 드라이버의 동작을 알 수 없었다.
3. **추정은 재서 확정한다.** `PROCESSLIST` 한 번, `jcmd` 몇 번으로 "그럴 것이다"가 "그렇다"가 됐다.
4. **무엇을 볼지 정하고 잰다.** `used`만 봤다면 "수정 후에도 메모리가 올라간다"고 잘못 결론 냈을 것이다.
5. **람다는 나중에 실행된다.** 메서드에 붙인 `@Transactional`은 메서드가 반환한 람다까지 감싸지 않는다.
6. **증상이 같아도 원인은 따로일 수 있다.** "다운로드가 느리다"에서 출발했지만 메모리 문제와 속도 문제는 별개였다.
