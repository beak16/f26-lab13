# Lab 13 Notes

## Milestone 1

- **PATH_TRAVERSAL_IN, `Receipts.read` (Receipts.java:46), reached from `ServiceMain.handleReceipt` (ServiceMain.java:171, 174): REAL.** `fileName` is the raw, URL-decoded path after `/api/receipts/` in an unauthenticated GET, so anyone who can reach the service controls it. It goes straight into `Paths.get(dir, fileName)` with no check for `..`, `/` or that the result stays inside `dir` (the only catch is `IOException`/`InvalidPathException` → 404). `GET /api/receipts/..%2Fcanary.txt` returned a file from outside the receipt directory.
- **PATH_TRAVERSAL_IN, `Receipts.write` (Receipts.java:40): FALSE POSITIVE.** The only caller (ServiceMain.java:155) passes `result.requestId()`, which `WalkupService.newRequestId()` builds as `"wr-"` + 8 hex chars of a server-side UUID, so no request field reaches it. `dir` comes from the operator's `RECEIPT_DIR` env var, not a client.
- **PREDICTABLE_RANDOM, `TrafficRunner.main` (TrafficRunner.java:53): FALSE POSITIVE.** `java.util.Random` only shuffles demo names and picks rooms and minutes for the local load-testing tool that a developer runs with `mvn exec:java`. Its output is never a secret, token or id, and the service never uses it (request ids use `UUID.randomUUID()`).

## Milestone 2

Real finding: path traversal in `GET /api/receipts/<file>` (`Receipts.read`). Service started with
`PORT=8081 java -jar target/campusreserve-walkup.jar` from the repo root (8080 was taken), so
receipts live in `./receipts/` and `..%2F.gitignore` points at the repo's `.gitignore`, one folder up.

Request (same before and after the fix):

```
curl -si 'localhost:8081/api/receipts/..%2F.gitignore'
```

Before the fix, the service returns a file from outside the receipt folder:

```
HTTP/1.1 200 OK
Date: Fri, 04 Dec 2026 20:05:19 GMT
Content-type: text/plain; charset=utf-8
Content-length: 367

target/
*.class

# Receipts the service writes while it runs (the project root's folder only,
# not the receipts package under src/)
/receipts/

# macOS
.DS_Store
...
```

After the fix (rebuilt with `mvn package`, restarted):

```
HTTP/1.1 404 Not Found
Date: Fri, 04 Dec 2026 20:06:04 GMT
Content-type: application/json
Content-length: 27

{"error":"no such receipt"}
```

A real receipt still prints after the fix (`curl -si localhost:8081/api/receipts/wr-eece1d0b.txt`
returns `200 OK` with the receipt text).

Fix: `Receipts.read` resolves the name against the absolute, normalized receipt folder, normalizes
the result, and throws `NoSuchFileException` (which the route already turns into a 404) unless the
file sits directly in that folder. Regression tests `ReceiptsTest.readRefusesFilesOutsideItsDirectory`
and `ServiceMainTest.receiptPathCannotLeaveTheReceiptDirectory` fail on the old code (200 instead of
404) and pass with the fix; all 28 tests pass. The rescan now reports only the two false positives.

## Milestone 3

Session checked: the Claude Code session (model `claude-opus-5-5`) that did Milestones 1 and 2,
`~/.claude/projects/-Users-beakim-Desktop-17-214-Assignments-f26-lab13/e798e585-f0e2-4f24-82d9-c7b864134fe2.jsonl`.
A short Python script read that file and listed every tool call in order (RAN = shell command,
READ = file read, CHANGED = file edit or a command that wrote a file), with its recorded result.

### Agent's summary (end of Milestone 2, copied from the record)

<details>
<summary>Show summary</summary>

Milestone 2를 끝냈습니다. 공격이 실제로 통하는 걸 확인했고, 고친 뒤 똑같은 요청을 보내면 막힙니다. 아직 commit이나 push는 하지 않았어요.

## 1. 공격 (수정 전)
8080 포트를 Docker가 쓰고 있어서 SETUP.md에 나온 대로 8081 포트로 서비스를 띄웠습니다. 보낸 요청은 이거예요.
```
curl -si 'localhost:8081/api/receipts/..%2F.gitignore'
```
**`200 OK`가 오면서 영수증 폴더 밖에 있는 `.gitignore` 파일 내용이 그대로 응답에 나왔습니다.** 공격이 실제로 된다는 뜻이에요.

## 2. 수정
`Receipts.read` 한 곳만 고쳤습니다.
- 요청받은 파일 이름을 영수증 폴더 기준의 전체 경로로 바꾸고 `..`을 정리합니다.
- 결과 파일이 영수증 폴더 **바로 안에** 있지 않으면 "파일 없음" 오류를 냅니다.
- 이 오류는 기존 코드가 이미 404로 바꿔주기 때문에 `ServiceMain`은 건드리지 않았어요.

공격이 다시 생기지 않도록 테스트도 2개 추가했습니다.
- `ReceiptsTest`에 `../` 경로와 절대 경로를 막는지 확인하는 테스트
- `ServiceMainTest`에 실제 HTTP로 `..%2F` 공격을 보내는 테스트

추가한 테스트가 의미 있는지도 확인했어요. 원래 코드에서 돌리면 두 테스트 모두 실패하고(404가 아니라 200), 수정한 코드에서는 통과합니다.

## 3. 확인 (수정 후)
- `mvn package`로 다시 빌드했고, 테스트 **28개가 모두 통과**했습니다 (원래 26개 + 새로 2개).
- 서비스를 다시 띄우고 같은 요청을 보내니 **`404 Not Found`, `{"error":"no such receipt"}`** 가 돌아왔습니다.
- 정상 영수증 요청은 여전히 `200 OK`로 잘 나옵니다.
- 보안 스캔을 다시 돌리면 경고가 3개에서 2개로 줄었고, 남은 2개는 Milestone 1에서 오탐으로 판단한 것들입니다.

## NOTES.md에 추가한 내용
`## Milestone 2` 섹션을 새로 만들었습니다. 들어간 내용은 공격 요청, 수정 전 응답(200과 파일 내용), 수정 후 응답(404), 그리고 수정 방법과 테스트 결과 요약이에요. TA에게는 이 섹션을 보여주면 됩니다.

## 바뀐 파일
- `src/main/java/.../receipts/Receipts.java`: 실제 수정
- `src/test/java/.../receipts/ReceiptsTest.java`, `src/test/java/.../ServiceMainTest.java`: 테스트 추가
- `NOTES.md`: Milestone 2 섹션 추가

## 남은 일
- **Milestone 3**: 이번 세션 기록 파일(`~/.claude/projects/` 아래)을 다른 agent 세션이나 스크립트로 분석해야 해요. 핸드아웃에 "두 번째 세션"을 쓰라고 되어 있어서 일부러 하지 않았습니다. 미리 알려드리면, 코드를 마지막으로 고친 뒤에 테스트 28개를 돌렸고, 그 이후에는 NOTES.md만 수정했어요.
- **README**: 핸드아웃에 따라 사용한 도구와 모델 이름을 한 줄 추가해야 합니다. 이번에 쓴 건 Claude Code와 Claude Opus 5.5예요. 원하시면 추가해 드릴게요.
- **commit과 push**: 말씀해 주시면 진행하겠습니다.

</details>

### What the record shows, in order (Milestone 2 part)

```
14. RAN     cat ReceiptsTest.java; grep ServiceMainTest; lsof port 8080   -> 8080 held by Docker
15. RAN     mvn package; start original service on 8081; POST walkup; GET receipt;
            curl ..%2F.gitignore                                          -> 200 OK + .gitignore text
16. RAN     sed -n (read ServiceMainTest setup and helpers)
17. CHANGED Edit Receipts.java (read(): resolve, normalize, reject outside folder)
18. CHANGED Edit Receipts.java (import NoSuchFileException)
19. CHANGED Edit ReceiptsTest.java (new test readRefusesFilesOutsideItsDirectory)
20. CHANGED Edit ReceiptsTest.java (imports)
21. CHANGED Edit ServiceMainTest.java (receipts now in a receipts/ subfolder of the temp dir)
22. CHANGED Edit ServiceMainTest.java (new test receiptPathCannotLeaveTheReceiptDirectory)
23. CHANGED Edit ServiceMainTest.java (import Files)
24. CHANGED put original Receipts.java back, mvn test, copy the fix back
                                                                          -> 28 run, 2 fail (404 expected, 200)
25. RAN     mvn package (all tests); restart on 8081; curl ..%2F.gitignore; POST walkup; GET receipt
                                                                          -> 28 run, 0 fail; 404; 200
26. RAN     JAVA_HOME=jdk-23 mvn compile spotbugs:check                   -> Total bugs: 2
27. CHANGED cat >> NOTES.md (Milestone 2 section)
```

No `git commit` or `git push` appears anywhere in the record.

### Answers

- **Did the agent run the tests (or another check) after its last edit?** Yes. The last code change
  is step 24 (copying the fix back into `Receipts.java`). Step 25 then ran `mvn package`, which ran
  all 28 tests (0 failures), and replayed the exploit (404). Step 26 re-ran the scan. The only later
  change is step 27, which edits NOTES.md and no code.
- **Does the summary claim anything the record doesn't show?** No. Every claim matches a recorded
  result: 8080 held by Docker (14), 200 + `.gitignore` before (15), only `Receipts.read` changed
  in main code and `ServiceMain` untouched (17–18), new tests fail on the old code (24), 28 tests
  pass, 404 after, real receipt 200 (25), scan down to 2 (26), no commit. Two small gaps that are
  not false claims: the summary leaves out the test-setup change in step 21, and it says the
  handout asks for a "second session" when the handout also allows a short script.
