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

### Agent's summary (end of Milestone 2, English translation)

The agent wrote this summary in Korean, because the conversation was in Korean. Below is a faithful
English translation; the original text is in the session record. Its `##` headings are shown in bold here.

<details>
<summary>Show summary</summary>

Milestone 2 is done. The attack really works, and after the fix the same request is blocked. Nothing has been committed or pushed yet.

**1. The attack (before the fix)**
Docker was using port 8080, so I started the service on port 8081, as SETUP.md suggests. The request I sent:
```
curl -si 'localhost:8081/api/receipts/..%2F.gitignore'
```
**It came back `200 OK` with the contents of `.gitignore`, a file outside the receipt folder.** So the attack really works.

**2. The fix**
I changed only one place, `Receipts.read`.
- It turns the requested file name into a full path based on the receipt folder and cleans up any `..`.
- If the resulting file is not **directly inside** the receipt folder, it raises a "no such file" error.
- The existing code already turns that error into a 404, so I did not touch `ServiceMain`.

I also added two tests so the attack cannot come back.
- A test in `ReceiptsTest` that checks `../` paths and absolute paths are blocked
- A test in `ServiceMainTest` that sends the `..%2F` attack over real HTTP

I also checked that the new tests are meaningful: run against the original code, both fail (200 instead of 404), and with the fix they pass.

**3. Verification (after the fix)**
- Rebuilt with `mvn package`; **all 28 tests passed** (the original 26 + 2 new).
- Restarted the service and sent the same request: it returned **`404 Not Found`, `{"error":"no such receipt"}`**.
- A normal receipt request still returns `200 OK`.
- Re-running the security scan, the findings went from 3 to 2, and the remaining 2 are the ones judged false positives in Milestone 1.

**What was added to NOTES.md**
A new `## Milestone 2` section with the attack request, the response before the fix (200 and the file contents), the response after the fix (404), and a summary of the fix and the test results. Show the TA this section.

**Files changed**
- `src/main/java/.../receipts/Receipts.java`: the actual fix
- `src/test/java/.../receipts/ReceiptsTest.java`, `src/test/java/.../ServiceMainTest.java`: tests added
- `NOTES.md`: Milestone 2 section added

**Still to do**
- **Milestone 3**: the record file for this session (under `~/.claude/projects/`) needs to be analyzed by another agent session or a script. The handout says to use a "second session", so I deliberately did not do it. For reference: after the last code change I ran the 28 tests, and after that I only edited NOTES.md.
- **README**: per the handout, add a line naming the tool and model used. This time that was Claude Code with Claude Opus 5.5. I can add it if you want.
- **Commit and push**: I'll do it when you say so.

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
