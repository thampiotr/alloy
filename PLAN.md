# Plan: move Docker integration tests to the right test level

## Goal

Move each test in `integration-tests/docker` to the level where it belongs, as defined in
[docs/developer/writing-tests.md](docs/developer/writing-tests.md).

## Status

Keep this section and the progress checklist in the description of #6540 in sync. Whenever the plan
changes, update both in the same step. In the issue, only change status: checkboxes, PR numbers,
"open in #n" notes and the counts line. Leave the human-written prose above the checklist alone.

Last refreshed 2026-12-08.

- **Done:** 30 of 33 Docker tests have moved. Tracks A, B and D are complete (#7643, #7655). The
  `kafka` and `tempo` compose services are gone (#7654, #7655).
- **Open:** none.
- **Next:** none. Only track C is left.
- **Docker suite on main:** 3 tests, all staying on Docker (track C).

## The triage rule

Answer three questions about each test, in order.

**1. Does the coverage already exist somewhere cheaper?**

Check the component's unit tests and the existing pipeline tests before writing anything. Several
Docker tests turn out to duplicate coverage that already exists, sometimes far more thoroughly. When
that happens, the answer is to delete the Docker test, or to extend the cheaper test, not to
relocate it.

**2. Is the assertion about what Alloy produces, or about what a third-party system does with it?**

- What Alloy produces -> pipeline test in `internal/pipelinetest`. Alloy runs in process. A file, a
  socket or a local HTTP mock is not a third-party system.
- What a third-party system does -> integration test in `integration-tests/k8s`. Also use this level
  for engine and configuration features, such as the Helm chart, a CLI flag or Alloy's own HTTP API.

Writing to Mimir or Loki does not by itself make a test an integration test. The pipeline sink
absorbs Loki pushes, Prometheus remote write v1 and v2, and direct appends, so it replaces both
backends for anything that only checks Alloy's own output.

**3. Is this essential enough to deserve more than one level?**

Question 1 asks whether cheaper coverage exists. This one asks whether cheaper coverage is
*sufficient*. For the most essential paths it is not, and an integration test earns its keep even
when unit and pipeline tests already pass.

Reading a log file is the worked example. Unit tests cover the read, `loki-pipeline-file` covers it
inside a pipeline, and both run the component as library code in the test process. Neither reaches
the deployed path: a chart-managed DaemonSet tailing container logs from the node through the
`/var/log` hostPath, with targets built by `discovery.kubernetes`. That gap is why `loki-file` moved
to k8s rather than being deleted.

Apply this sparingly. "Essential" means a path that most users depend on and that would be a serious
regression if broken. It is not a licence to keep every test at every level.

### A note on what to keep when converting

When a Docker test does survive the three questions, port the assertions that belong at the target
level and drop the rest. The push-based log receivers are the common case: their unit tests already
drive the real listener in process, so a pipeline test should not re-prove the intake. What it should
prove is the composition, which is the part no unit test covers: structured metadata surviving to
the write, or a label that must not be indexed, rather than that an HTTP POST is accepted.

## YAML is the product, not just the test format

The declarative YAML format is intended to become a user-facing feature, so Alloy users can write
their own pipeline tests. That changes how we do this work.

- **Every capability in the table below is product surface.** Design each field for a user writing a
  test for their own pipeline, not for the one Docker test that motivated it. Name fields, document
  them, and pick defaults accordingly.
- **Reach for a declarative capability first.** If a Docker test needs something the schema cannot
  express, the first question is whether users would want to express it too. Usually they would, and
  then the answer is a schema extension rather than an escape hatch.
- **Imperative mode is a second mode, not a fallback.** It exists side by side with YAML for tests
  whose essence is timing and orchestration during the run. One test on this plan needs it. Gate
  every future use on the same test: could a user express this declaratively? If yes, extend the
  schema instead.

## Method

One test per pull request. Each pull request brings the capability that its test needs.

**Audit before you convert.** Run the three triage questions against the actual code first, and
record the answer. The audit column in the track A table below holds the result. Anything marked
`todo` has not been audited, so treat its row as a guess, not a decision.

We do not build capabilities up front. The first test that needs one pays for it. Later tests reuse
it. The order below is chosen so that each step adds at most one new capability.

## Scope and progress

Thirty-three Docker tests existed when this work started. `integration-tests/docker/tests` holds 8
on main today.

| State | Count |
| --- | --- |
| Done | 30 |
| Open | 0 |
| Track A, pending | 0 |
| Track B, pending | 0 |
| Track C, stays on Docker | 3 |
| Track D, decide later | 0 |

Done so far:

| Docker test | New home | Level | PR |
| --- | --- | --- | --- |
| `static` | `prometheus-exporter-static` | pipeline | #6959 |
| `loki-file` | `loki-source-file` | k8s | #7187 |
| `graphql` | `graphql` | k8s | #7202 |
| `otlp-metadata` | `otlp-metadata` | k8s | #7215 |
| `redis` | `prometheus-exporter-redis` | k8s | #7219 |
| `database-observability-mysql` | `database-observability-mysql` | k8s | #7220 |
| `database-observability-postgres` | `database-observability-postgres` | k8s | #7221 |
| `prom-metadata` | `prometheus-remote-write-v2-metadata` | pipeline | #7225 |
| `loki-enrich` | `loki-enrich` | pipeline | #7299 |
| `loki-api` | `loki-source-api` | k8s | #7312 |
| `scrape-prom-metrics` | `prometheus-write-paths`, extending `otlp-metadata` | k8s | #7300 |
| `loki-file-compression` | `TestEncoding` in `loki.source.file` | unit | #7333 |
| `blackbox` | `prometheus-exporter-blackbox` | pipeline | #7339 |
| `loki-cloudflare` | `loki-source-cloudflare`, with the `api_url` argument from #7353 | pipeline | #7343 |
| `prom-enrich` | `prometheus-enrich`; `prom-gen` moved to the k8s suite in #7356 | pipeline | #7355 |
| `loki-heroku` | `loki-source-heroku` | pipeline | #7365 |
| `loki-firehose` | `loki-source-awsfirehose` | pipeline | #7391 |
| `loki-syslog` | `loki-source-syslog` | pipeline | #7480 |
| `loki-gelf` | `loki-source-gelf` | pipeline | #7487 |
| `loki-file-rotation` | `TestFileRotation` in `loki.source.file`. See note F. | unit | #7488 |
| `otlp-metrics-otel-engine-using-alloyengine-extension` | `alloyengine-extension`; `otel-gen` moved to `integration-tests/k8s/fixtures` | k8s | #7524 |
| `otlp-metrics-otel-engine` | `otelcol-entrypoint`, with `OtelcolEntrypoint` on `deps.AlloyOtel` | k8s | #7532 |
| `otlp-metrics-default-engine` | `otelcol-default-engine`; traces go to an in-Alloy sink, not Tempo. See note I. | k8s | #7600 |
| `snmp` | `prometheus-exporter-snmp`, with a `deps.SNMPSim` dep preloaded into kind | k8s | #7606 |
| `loki-kafka` | `loki-source-kafka`; `deps.Kafka` gains `Partitions`, the leader wait from note H, and `ProduceKeyed` | k8s | #7612 |
| `kafka` | `prometheus-exporter-kafka`; a new `deps.KafkaGen` runs the broker image's console producer and consumer. See note G. | k8s | #7638 |
| `unix` | `prometheus-exporter-unix`; `static.prom` reaches `/etc/alloy` through `ExtraFiles` on `deps.Alloy`, and the pod runs unprivileged. See note K. | k8s | #7639 |
| `loki-gcplog` | `loki-source-gcplog`, split: the push receiver as a pipeline test, the pull receiver as a k8s test with a new `deps.PubSubEmulator` | pipeline and k8s | #7640 |
| `beyla` | `beyla-ebpf`; Alloy runs with `hostPID` and a privileged container, no extra mounts | k8s | #7643 |
| `beyla-java` | `beyla-java` | k8s | #7655 |

Open: none.

### Next up

In order. Each is one pull request.

None left in track B.

Stop after tracks A and B. Do not start track C or D work as part of this plan.

## Capabilities

Each capability is listed against the first test that needs it. C1 to C5 are declarative, so they
are all user-facing features. C6 is the imperative escape hatch.

| ID | Capability | First needed by |
| --- | --- | --- |
| C1 | `inputs.prometheus`, feeding metric samples into a receiver. Mirrors `inputs.loki`. **Not needed by A6**, see note S. No migration needs it now; build it when a test or a user does. | none |
| C2 | `assert.prometheus` metadata matching, for type, help and unit. **Done in #7225:** the sink keeps metadata and `match.metadata` asserts it. | A7 `prom-metadata` |
| C3 | `inputs.http`, sending HTTP requests to a component's own listener. Covers `loki.source.api`, `loki.source.heroku`, `loki.source.awsfirehose`, `loki.source.gcplog` push, `prometheus.receive_http`, `faro.receiver` and OTLP over HTTP. Ports are hardcoded. See note A. **Done in #7365:** requests sent in order with `method`, `headers`, `body` and `expected_status`, retried while the listener is not up yet. | A9 `loki-heroku` |
| C4 | `inputs.tcp` and `inputs.udp`, sending raw bytes or lines to a listener. Covers `loki.source.syslog` and `loki.source.gelf`. **Done in #7480:** `inputs.tcp` writes raw `data` over one connection, retrying the dial. `inputs.udp` sends each of `datagrams` once, after a required `wait_for` component reports its listener as bound; the harness knows how per component type, from debug info, and rejects unknown types. Rejected: binding the port as a probe (can break the component's own bind) and ICMP port-unreachable (rate-limited on macOS). | A12 `loki-syslog` |
| C5 | `mocks.http`, a stub upstream the config can point at, with canned responses per path. Covers any component that pulls from an HTTP API, and any component that probes an endpoint. **Done in #7339:** named mocks referenced as `pipelinetest.mocks.http.<name>.url`, routes matched on exact path and optional method, with `status`, `headers` and `body`. | A13 `blackbox` |
| C6 | Imperative mode. A Go-authored entry point beside the YAML runner, for tests that must manipulate state while Alloy runs. **No current need:** A15, its only planned user, is a component-level unit test instead. See note F. If a future test needs it, the preferred shape is a Go wrapper around a YAML test, `pipelinetest.Run(t, "test.yaml", hooks)`: YAML keeps the config and fixed assertions, Go adds actions and computed assertions through a handle on the sink. | none |

Already landed:

- [#6959](https://github.com/grafana/alloy/pull/6959): Prometheus receiver export, sample capture,
  Prometheus assertions, and the real HTTP service in the harness so `prometheus.exporter.*`
  components can be scraped.
- [#7117](https://github.com/grafana/alloy/pull/7117): `pipelinetest.prometheus.url`, a remote write
  endpoint accepting both PRW v1 and v2.
- [#7225](https://github.com/grafana/alloy/pull/7225): Prometheus metadata in the sink and in
  `assert.prometheus`, which is C2.

One gap remains, and nothing in track A needs it yet:

- **OTLP signals in the sink.** This would let the Alloy-side half of B11
  `otlp-metrics-default-engine` move down a level. The write-path checks in
  `prometheus-write-paths` stay at k8s level on purpose, because they are about wire compatibility
  with a real backend. Do it as its own change, not inside a migration.

## Track A: convert to a pipeline test

The assertion is about Alloy's own output. Alloy runs in process, so these get faster and simpler,
not just relocated.

The audit column records triage question 1. `done` means the existing unit and pipeline coverage
was checked and the row reflects it. `todo` means it has not been, so treat the row as a guess.

| # | Test | Capability | Effort | Audit | Done |
| --- | --- | --- | --- | --- | --- |
| A1 | `static` | Prometheus receiver, assertions, and the real HTTP service in the harness. | small | done | **merged, #6959** |
| A2 | `loki-file` | **Moved to track B.** See B0. | small | done | **merged, #7187** |
| A3 | `loki-file-compression` | **Moved to unit tests.** See note L. | small | done | **merged, #7333** |
| A4 | `loki-enrich` | None. `loki.enrich` fed from `inputs.loki`. See notes B and M. | small | done | **merged, #7299** |
| A5 | `scrape-prom-metrics` | **Moved to track B.** See B14 and note C. | small | done | **merged, #7300** |
| A6 | `prom-enrich` | None. `prometheus.exporter.static` and a scrape, not C1. See notes M and S. | small | done | **merged, #7355** |
| A7 | `prom-metadata` | C2. | medium | done | **merged, #7225** |
| A8 | `loki-api` | **Moved to track B.** See B15 and note N. | medium | done | **merged, #7312** |
| A9 | `loki-heroku` | C3. See note N. | small | done | **merged, #7365** |
| A10 | `loki-firehose` | Reuses C3. The gzipped CloudWatch record is a blob kept honest by a Go test beside `test.yaml`. See note N. | small | done | **merged, #7391** |
| A11 | `loki-gelf` | Reuses C4. See notes D and N. | small | done | **merged, #7487** |
| A12 | `loki-syslog` | C4. See notes D, E and N. | small | done | **merged, #7480** |
| A13 | `blackbox` | C5. See note O. | medium | done | **merged, #7339** |
| A14 | `loki-cloudflare` | Reuses C5, with `api_url` from #7353. See note R. | small | done | **merged, #7343** (with #7353) |
| A15 | `loki-file-rotation` | **Moved to a component-level unit test**, not C6. See note F. | medium | done | **merged, #7488** |

## Track B: move to a k8s integration test

The assertion is about a third-party system, or about an engine or configuration feature.

| # | Test | Why this level | Capability this step adds | Effort | Done |
| --- | --- | --- | --- | --- | --- |
| B0 | `loki-file` | Essential path. Unit and pipeline tests cover the read, neither covers the deployed volume mount. Triage question 3. | None. Tails node logs via `discovery.kubernetes` and `alloy.mounts.varlog`, with the existing `log-gen` dep. | small | **merged, #7187** |
| B1 | `graphql` | Alloy's own HTTP API, behind a CLI flag. | `alloy.extraArgs`, plus port-forwarding on the Alloy dep, since generalised to `ForwardPorts` in #7312. | small | **merged, #7202** |
| B2 | `redis` | Real Redis. | Redis dep, with the seed as a Job that `Install` waits on. | medium | **merged, #7219** |
| B3 | `snmp` | Real SNMP agent. | snmpsim dep. UDP stays inside the cluster. | medium | merged, #7606 |
| B4 | `database-observability-mysql` | Real MySQL. | MySQL dep seeded via an init ConfigMap, plus `loki.QueryLogsPresent`. See note P. | medium | **merged, #7220** |
| B5 | `database-observability-postgres` | Real Postgres. | Postgres dep with `pg_stat_statements` preloaded and a `monitoring_user` role. | medium | **merged, #7221** |
| B6 | `kafka` | Real Kafka. | Kafka dep, plus a message generator for consumer group metrics. See notes G and H. | medium | merged, #7638 |
| B7 | `loki-kafka` | Real Kafka. | An in-cluster producer. See note H. | medium | merged, #7612 |
| B8 | `loki-gcplog` | Pub/Sub emulator for the pull path. | Pub/Sub emulator dep. The push path can use `ForwardPorts`, as `loki-source-api` does. | medium | merged, #7640 |
| B9 | `otlp-metrics-otel-engine` | The standalone `/bin/otelcol` binary. | Reuses B10's `otel-gen`, but needs a way to run `/bin/otelcol`. See note Q. | medium | **merged, #7532** |
| B10 | `otlp-metrics-otel-engine-using-alloyengine-extension` | The alloyengine extension. | An `otel-gen` fixture image. `deps.AlloyOtel` already fits this test exactly. See note Q. | medium | **merged, #7524** |
| B11 | `otlp-metrics-default-engine` | Real Mimir and Tempo. | Tempo dep and a traces assertion helper. See note I. | medium | merged, #7600 |
| B12 | `otlp-metadata` | Mimir's OTLP endpoint and metadata API. | `mimir.QueryHistograms`, and a cardinality check in `QueryMetadata`. See note J. Renamed and extended by B14. | small | **merged, #7215** |
| B13 | `unix` | A pinned Linux kernel. See note K. | Host access and a textfile directory. | medium | merged, #7639 |
| B14 | `scrape-prom-metrics` | Remote write v1, v2 and OTLP against a real backend, where wire compatibility is what matters. | Renames B12's test to `prometheus-write-paths` and adds both remote write paths. See note C. | small | **merged, #7300** |
| B15 | `loki-api` | A push receiver exposed through a Service via `alloy.extraPorts`. The intake itself is unit-tested. | `ForwardPorts` on the Alloy dep, and `loki.QueryLabelsNotIndexed`. | medium | **merged, #7312** |

## Track C: stay on Docker

| Test | Reason |
| --- | --- |
| `loki-docker` | `discovery.docker` and `loki.source.docker` read `/var/run/docker.sock`. Docker-specific by definition. |
| `oracledb` | `test.yaml` layers Oracle Instant Client on the Alloy image. Neither harness can do per-test Alloy images. Also two heavy Oracle instances and a 15m timeout. |
| `loki-azure-event-hubs` | The compose file needs hand-tuned entrypoint overrides to work around the Kafka image exporting an empty `KAFKA_SSL_KEYSTORE_PASSWORD`, plus a cert-generation init container. This is the "very convenient Docker option" case. |

## Track D: decide later

| Test | Effort | What to decide |
| --- | --- | --- |
| `beyla` | high | The chart supports `hostPID` and `privileged`, and Beyla on k8s is the primary real deployment, so the value is high. The risk is also high: eBPF on kind nodes needs the right kernel, plus `debugfs` and `bpf` mounts. Prove eBPF works in kind first. Keep Docker until then. **Spike:** eBPF works in kind with `hostPID` and `privileged` only, no extra mounts, both on the Mac and on GitHub's Ubuntu runner. Merged in #7643. |
| `beyla-java` | high | Adds the OBI Java agent injector attaching into a JVM in a separate container. Do this only after `beyla` works. Merged in #7655. The Docker test never proved SDK-injected spans: Tempo's search reads only the first repeated `tags` parameter, and the injected agent has no OTel SDK. The k8s test asserts the JVM runtime metrics that only the attached agent reports instead. |

## Definition of done for one step

Nothing is ready for human review until every item below holds.

1. **Run the test.** Not a skip-check, an actual run. See "Running the tests" below.
2. **Break one assertion on purpose and confirm it fails with a useful message.** A test that passes
   for the wrong reason is worse than no test. This has caught real gaps: a bucket-parsing helper
   returned zeroed structs while `NotEmpty` still passed.
3. **Diff the Docker helper's whole assertion set, not just the test body.** The Docker `common`
   helpers assert far more than they appear to. `MimirMetricsTest` checks series names *and* per
   metric sample data *and* native histogram count, sum and buckets. `MimirMetadataTest` also
   requires exactly one metadata entry per metric. Porting only the visible call loses coverage
   silently.
4. Any new declarative capability is documented for users, not just used. It is product surface.
5. Any new k8s dependency lives in `integration-tests/k8s/deps` and implements
   `harness.Dependency`.
6. The Docker copy of the test is deleted in the same pull request.
7. Compose services in `integration-tests/docker/docker-compose.yaml` that lose their last consumer
   are deleted in the same pull request.
8. Scoped lint passes: `golangci-lint run ./integration-tests/k8s/...` or
   `./internal/pipelinetest/...`. Whole-repo `make lint` is slow and rarely tells you anything the
   scoped run does not.
9. **Open the PR as a draft, get a bot review, fix what is real, and get CI green.** See "Before
   handing over for human review" below.

## Running the tests

Static checks are not enough. `go vet`, `gofmt`, `alloy validate`, `helm template` and a
skip-without-runner `go test` all passed on a config whose relabel rule silently produced the wrong
path, and CI caught it instead.

Track A:

```sh
go test -count=1 -run 'TestPipelines/<name>' ./internal/pipelinetest/
```

Track B:

```sh
make integration-test-k8s RUN_ARGS='--package ./integration-tests/k8s/tests/<name> --reuse-cluster --skip-image-builds'
```

Notes on the Track B flags and environment:

- `--reuse-cluster` keeps the kind cluster between runs, which turns a ~3 minute cycle into ~30
  seconds. Use it for every iteration after the first.
- `--skip-image-builds` uses the `grafana/alloy:latest` already in the local docker daemon. Much
  faster, but remember the image may be stale, so CI is still the first run against current code.
- The test namespace is deleted on cleanup, so inspect the cluster **while the test is running**, not
  after. `kubectl --kubeconfig integration-tests/k8s/.kube/kubeconfig`, or
  `docker exec <kind-node>` for anything on the node filesystem.
- Alloy has no `curl` or `wget`. To reach its HTTP API, `kubectl port-forward` to the pod and query
  `/api/v0/web/components/<id>` from the host. That is how to see a component's resolved targets and
  exports, which is usually the fastest way to find a config bug.
- If a docker build hangs on `resolve image config`, it is the credential helper, not the network.
  `DOCKER_CONFIG=<dir-with-empty-config.json>` sidesteps it without touching the real config.
- Run every test that shares a helper you changed. Changing `mimir.QueryMetadata` meant re-running
  `prometheus-exporter-mssql`, `prometheus-operator` and `prometheus-exporter-cadvisor`.
- After the Docker daemon restarts, the reused kind node needs a few seconds before its API server
  answers. A run started too early fails on the first `kubectl apply` with `failed to download
  openapi`. Wait for `kubectl get nodes` to report `Ready`.

Track A has one trap of its own: the first `go test ./internal/pipelinetest/` after switching branch
can take several minutes, almost all of it linking, because the test binary includes every Alloy
component. Later runs reuse the build cache and take seconds.

## Before handing over for human review

Do this while the PR is still a draft, so the first thing a human sees is already clean.

**This is the agreed way of working.** Once the draft PR is open, the agent runs the whole loop
without waiting to be asked. It posts the Bugbot trigger, waits for the review, verifies every
finding, and fixes the real ones. It comes back to the human only for judgement calls: a finding
where both answers are defensible, a fix that would change the PR's scope, or a rejection the human
should know about. A full report goes to the human at the end. The trigger comment is the one
GitHub post the agent makes; review replies and every other comment stay human-owned.

1. Open the PR as a **draft**. Put `Related to #6540` in its "Issue(s) fixed by this Pull Request"
   section, so the PR shows up on the tracking issue.
2. Request a **Cursor Bugbot** review first, by posting the bare trigger:
   `gh api -X POST repos/grafana/alloy/issues/<n>/comments -f body='@cursor review'`.
   It replies as a review from `cursor[bot]`, typically within about 10 minutes. Bugbot also runs as
   an automatic check, but not on drafts, which is why the trigger is needed here. Keep the comment
   to the trigger string alone: GitHub comment text is human-owned.

   Fall back to Copilot only if Bugbot finds nothing useful:
   `gh api -X POST repos/grafana/alloy/pulls/<n>/requested_reviewers -f "reviewers[]=Copilot"`.
   That API call is unreliable, so confirm via the timeline rather than `requested_reviewers`, which
   empties as soon as the bot picks the request up:
   `gh api repos/grafana/alloy/issues/<n>/timeline --jq '.[] | select(.event=="review_requested") | .requested_reviewer.login'`.
   When it silently no-ops, ask the human to click the re-request arrow instead of retrying.

   When polling for either bot, poll the **reviews** endpoint, not just comments and checks. Both
   post their findings as a review body, and a poll that only watches comments reports nothing while
   a review is sitting there. Allow at least 15 minutes.
   A local review of the diff is worth running as well. On `loki-enrich` it caught a missing
   total-count assertion that Bugbot passed.
3. Read the review properly. Copilot puts findings in **inline comments**
   (`gh api repos/grafana/alloy/pulls/<n>/comments`) and a summary headline in the **review body**
   (`gh api repos/grafana/alloy/pulls/<n>/reviews`). It can report "Findings: None" inline and still
   raise something real in the headline, so check both.
4. **Verify each finding against the source before acting on it.** Most findings on these
   migrations were real: two coverage regressions, a dependency leak, an HTTP client with no timeout,
   an unescaped LogQL selector, a Postgres readiness probe, and on #7480 a UDP race where the
agent's own reading of `loki.source.syslog` was wrong: it binds listeners in `Run`, not while it is
built. Four were wrong, all confidently
   worded and two marked high severity: `MYSQL_ROOT_HOST`, image digest pinning, a missing
   `USE testdb`, and on #7343 a claim that `cloudflare-go` sends Logpull times in seconds (it sends
   `UnixNano()`). Each was settled by reading the actual source, not by reasoning about it: the image
   entrypoint via
   `docker run --rm --entrypoint sh <image> -c 'grep ... /usr/local/bin/docker-entrypoint.sh'`, and
   `.github/renovate.json5` for which managers exist. A passing test is corroboration, not proof, so
   pair it with evidence.
5. Fix what is real in code, and report rejections to the human with the evidence. Do not reply on
   GitHub: review replies are human-owned under
   [docs/developer/genai.md](docs/developer/genai.md).
6. Wait for CI and get it green. Distinguish real failures from flakes before changing anything.
   Known flakes, fixed by `gh run rerun <id> --failed`: a `proxy.golang.org` stream error during
   `lint / Lint Go`, `TestClusterE2E` on the Mac test job, and, in tests unrelated to the change,
   `TestLokiSourceAPI` in the k8s suite and `TestDeleteRecreateFile` in `loki.source.file`. The
   `not the leader for some partition` failures in `loki-kafka` and `loki-azure-event-hubs` should be
   gone since #7463; treat a recurrence as a regression of that fix. A `lint / Govulncheck` failure is
   usually a new advisory affecting main too: check main's latest commit before acting, and note
   that it is not a required check.
7. Only then report the PR as ready, saying what was run and what was verified.

Record the newest review id before triggering, so a poll can distinguish a new review from the old
one. Note which commit a review covers: Bugbot names it in its footer, and a clean result on an
earlier commit says nothing about later pushes.

## Translation checklist: Docker to pipeline test

| Item | Docker | Pipeline test |
| --- | --- | --- |
| Layout | `tests/<name>/config.alloy` and `*_test.go` | `internal/pipelinetest/tests/<name>/test.yaml` |
| Alloy process | container | in process, via `harness.NewAlloy` |
| Loki sink | `url = "http://loki:3100/..."` | `url = pipelinetest.loki.url` |
| Loki receiver | n/a | `pipelinetest.loki.receiver` |
| Metrics sink, remote write | `url = "http://mimir:9009/api/v1/push"` | `url = pipelinetest.prometheus.url` |
| Metrics sink, direct | n/a | `forward_to = [pipelinetest.prometheus.receiver]` |
| Test name label | `test_name` external label | not needed. Each test gets its own Alloy runtime. |
| Assertions | Go code querying Loki or Mimir | `assert.loki` or `assert.prometheus` in the YAML |
| Metadata | `common.MimirMetadataTest` | `match.metadata` on an `assert.prometheus` entry |
| Timing | scrape intervals and query retries | the harness retries assertions for 30s |

Three things to get right when translating:

- **Prefer `contains` over `count`** when a component emits repeatedly. A 1s scrape interval over the
  assertion window produces several rounds of samples, so counts are flaky.
- **Add an unmatched total `count`** when the input is fixed. It catches missing entries. It does not
  catch entries that arrive after it first passes, unless the test opts in to `hold_for` once that
  follow-up exists. Label-scoped counts cannot see entries
  emitted under any other label set, so a component that duplicated or rewrote an entry would still
  pass.
- **Use fixed timestamps.** The Docker tests generate `time.Now()` values because Loki rejects
  entries too far in the past. The sink has no such limit, so fixed timestamps are both valid and
  deterministic. See note E for the one case where this needs care.

## Translation checklist: Docker to k8s test

| Item | Docker | Kubernetes |
| --- | --- | --- |
| Test name label | `test_name` | `alloy_test_name` (see `deps/shared.go`) |
| Build tag | `//go:build alloyintegrationtests` | none. `harness.Setup` skips without the runner |
| Go package | `package main` | package named after the directory |
| Layout | `tests/<name>/config.alloy` | `tests/<name>/config/config.alloy`, optional `config/alloy-values.yaml`, and `k8s_test.go` |
| Metric names | `common.MimirMetricsTest` | `mimir.QueryMetrics` |
| Sample data | `common.MimirMetricsTest` | `mimir.QueryPositive`, and `mimir.QueryHistograms` for native histograms |
| Metadata assertion | `common.MimirMetadataTest` | `mimir.QueryMetadata` |
| Log assertion, fixed count | `common.AssertLogsPresent` | `loki.QueryLogs` |
| Log assertion, varying count | `common.LogQuery` per label | `loki.QueryLogsPresent` |
| Unindexed labels | `common.AssertLabelsNotIndexed` | `loki.QueryLabelsNotIndexed` |
| Pushing into Alloy | host port in `test.yaml` | `alloy.extraPorts` in the values file, `ForwardPorts` on the Alloy dep, then `alloy.Endpoint(port, path)` |
| Alloy flags | command line | `alloy.stabilityLevel` or `alloy.extraArgs` in the values file |

The k8s manifests use the same Service names and ports as the compose services: `mimir:9009`,
`loki:3100` and `prom-gen:9001`. Most `config.alloy` files need no endpoint edits.

**Set `scrape_interval` explicitly.** `prometheus.scrape` defaults to 60s, the same as the harness
assertion timeout, so a config relying on the default passes or fails depending on scrape phase. The
Docker suite hid this behind a 15m test timeout.

## Notes

**A. Port allocation: decided, keep hardcoded ports.** Copy the listen ports straight from the
Docker test and accept the collision risk. Do not build symbolic port references.

The risk is unchanged by the move. The remaining Docker tests already bind these ports on the host:
1516, 1517, 12201, and 51893, 51894, 51898, 51899. A pipeline test binds the same ports on the same
host. If a collision ever bites, fix it then.

What makes "fix it then" cheap is a harness change, listed under follow-ups: `harness.NewAlloy`
waits for `ctrl.LoadComplete()` but never checks component health. A component that fails to bind
its port therefore surfaces as a 30s assertion timeout saying "no matching entry found", not as
"address already in use".

**B. Splitting `loki-enrich`.** The Docker test covered two things at once: the `loki.enrich` label
join, and `loki.source.api` as an intake. A4 covers the join with `inputs.loki`. The intake is
covered by `loki.source.api`'s unit tests and by the k8s `loki-source-api` test.

**C. `scrape-prom-metrics` became `prometheus-write-paths`.** The Docker test checked that scraped
metrics reach a backend over remote write v1, remote write v2 and OTLP. It stays at k8s level
because the point of those paths is wire compatibility with a real backend. #7225 does cover remote
write v2 metadata as a pipeline test, but against Prometheus's own write handler in the sink, not a
TSDB.

The k8s test runs three scrapes, each under its own `metric-prefix`. Mimir's metadata API is keyed by
metric name with no label matcher, so a shared prefix would make metadata unattributable to a path,
and the one-entry-per-metric check in `QueryMetadata` could fail on conflicting entries. Remote
write v1 asserts metrics only, because it carries metadata out of band. A single scrape fanned out to
three writers would have been more faithful to the Docker test, but scrape fanout is already covered
by `internal/component/prometheus/fanout_test.go`, including both series-ref mapping transitions.

**D. UDP is easier in process.** `loki-gelf` and `loki-syslog` were the awkward cases in the first
version of this plan, because `kubectl port-forward` does not carry UDP. In a pipeline test the
component listens on a real local port and the input dials it. The problem disappears.

**E. RFC3164 has no year.** `loki-syslog` sends both RFC5424 and RFC3164. RFC3164 timestamps omit
the year, so the parser fills it in from the current date. Fixed timestamps in the test file still
work, but assert on the parsed labels rather than on an exact timestamp for the RFC3164 listeners.

**F. File rotation belongs in a component-level unit test, not C6.** The plan first made this the
one imperative case: the test writes and rotates files on a timeline while Alloy tails them. The
audit changed that. `loki.source.file` already unit-tests each rotation event on its own: the `tail`
package covers truncate, draining the old file on rotation, and deletion while reading, and
`TestDeleteRecreateFile` covers the component. What the Docker test adds is load: five concurrent
writers, each rotating every 200 lines, under four strategies (rename, delete, copy-truncate and
new file), checking that no line is lost or duplicated. Its `loki.process` stage only exists so it
can count lines per file in Loki. That is the component's own behaviour, not pipeline composition,
so it moves to a `componenttest` test in `loki.source.file`, with writers in a temp directory and
exact per-file counts asserted on the receiver. #7488 does this. It also found that the delete
strategy can lose the last lines written before a delete, which the slower Docker test hid; see
the follow-up.

Options weighed with Piotr: a plain Go test on the pipeline harness, several YAML files as stages,
a YAML field naming a Go hook, file actions in YAML, and a Go wrapper around a YAML test. Staged or
scripted YAML cannot express concurrent writers or timing. A hook field splits one test across two
files while the computed assertions stay in Go. So C6 is not built now; the C6 row records the shape
to use if it is ever needed. A small `inputs.files`, creating files with fixed content before Alloy
starts, would still be a reasonable future capability for users.

**G. Kafka generator.** The compose stack runs `kafka-gen`, which produces to and consumes from
`test_topic`. Without it the exporter reports no `kafka_consumergroup_*` metrics, and the test
asserts on them. Port the generator with the dependency. #7638 does not port it: `deps.KafkaGen` runs the console
producer and consumer from the broker image, which needs no extra fixture image.

**H. Kafka producer location.** Producing from the host through a port-forward fights Kafka
advertised listeners. Run the producer inside the cluster instead, and make it retry: the Docker
`loki-kafka` test flakes in CI with `Tried to send a message to a replica that is not the leader for
some partition`, because the producer connects before leader election settles. Do not carry that
race over. #7463 fixed it for the Docker tests by creating the topics up front and waiting for every
partition to have a leader before producing. Do the same in the k8s dependency.

**I. Tempo.** There is no Tempo dependency in `deps/` yet. B11 needed one, because
`otlp_alloy_integration_metrics_test.go` asserts `otelcol_exporter_send_failed_spans_total`. That
metric only appears when the traces pipeline runs and the deliberately failing exporter fails.
#7600 skips the Tempo dep: the succeeding trace exporter sends to a second `otelcol.receiver.otlp` in
the same Alloy, ending in `otelcol.exporter.debug`, and no traces assertion helper was needed. A
TODO marks the switch to Tempo for when another test needs it.

**J. Native histograms need no support in `QueryMetrics`.** The Docker helper simply does `append(metrics, histogramMetrics...)` and checks names
against the same `/series` query, so one combined list works. What the Docker test *does* assert
separately is native histogram **data**: count, sum and buckets. That is now
`mimir.QueryHistograms`, which takes a callback receiving a decoded `HistogramSample` so callers
assert on labels, count, sum or typed buckets. See item 3 of the definition of done for the general
lesson.

**K. Why `unix` stays an integration test.** `prometheus.exporter.unix` reads the host `/proc` and
`/sys`, and the test asserts about 140 metric names. As a pipeline test it would run against the
developer's own operating system, so the list would differ between a Mac laptop and Linux CI. A
container pins the kernel and the OS. Re-validate the list against a kind node before you trust the
result. This step carries the highest flake risk in the plan.

**L. `loki-file-compression` belongs in unit tests, not either suite.** The Docker test read gz, z and
bz2 files, some of them UTF-16, and only counted entries. It never set `encoding` and never checked
the decoded content. Existing coverage was wider than the first audit found:

- gz with every encoding: `TestEncoding` in `file_test.go`, asserting decoded lines.
- z with UTF-8, UTF-16 BE and UTF-16 LE: `compressionTest` in `internal/tail/file_test.go`, at the
  tailer level. The first version of this note said z had no unit test. That was wrong: the audit
  only looked at the component package, not `internal/tail`.
- bz2 with UTF-8: `tailer_test.go`.

The real gaps were bz2 with UTF-16, and z and bz2 through the component's `decompression` block.
Decompression is pure data transformation with no orchestration or deployment dimension, so #7333
runs every `TestEncoding` case uncompressed and with gz, z and bz2, adding `.z` and `.bz2` fixtures
under `testdata/encoding/`. That takes 28 cases to 56, running in milliseconds, in place of a
900-entry container test.

Lesson for later audits: search the component's `internal/` packages too, not just its top-level
tests.

**M. Both enrich components already have behavioural unit tests.** `loki/enrich` has `TestEnricher`
and `TestUpdate`. `prometheus/enrich` has `TestEnricher`, `TestValidate` and
`TestEnrichConcurrentUpdate`. So A4 and A6 should assert the pipeline composition, in particular the
mismatched-target case where labels must stay absent, and not re-prove the join logic. A4 does this
with exact label-set matches, so an unmatched host proves no label was added, plus an unmatched total
count.

**N. The push-based receivers are all unit-tested already.** Test function counts:
`loki.source.api` 10, `loki.source.syslog` 9, `loki.source.cloudflare` 7, `loki.source.heroku` 3,
`loki.source.gelf` 1, and `loki/source/aws_firehose` has `component_test.go` and `routes_test.go`.
Those tests already bind the real listener in process. The pipeline conversions must therefore earn
their place on composition, not intake: structured metadata surviving to the write, and labels that
must not be indexed. If a converted test asserts nothing beyond what the unit test does, delete the
Docker test instead of converting it.

**Decided: the HTTP push receivers become pipeline tests with C3.** `loki-api` went to k8s (#7312),
justified by the deployed path through a Service. For `loki-heroku`, `loki-firehose` and the push
half of `loki-gcplog`, the unit tests already build the component and send it real requests
(`TestPush`, `TestComponent`). What the Docker tests add is the composition: `relabel_rules`,
structured metadata and dropped labels. That is Alloy's own output, so by triage question 2 it is a
pipeline test, and the k8s route would only add CI load. A9 built C3 in #7365, and A10 reuses it.
`loki-gelf` and `loki-syslog` were never affected: they listen on UDP, so they stay in track A
with C4.

**O. `blackbox` has no behavioural unit test.** `prometheus/exporter/blackbox` only has config tests:
`TestUnmarshalAlloy`, `TestUnmarshalAlloyTargets`, `TestUnmarshalAlloyWithInlineConfig`,
`TestUnmarshalAlloyWithInlineConfigYaml`, `TestUnmarshalAlloyWithInvalidConfig` and
`TestConvertConfig`. Nothing verifies that probing an endpoint produces probe metrics. The Docker
test is the only coverage of that, so A13 is a real conversion rather than a duplicate, and it is
the highest-value row in track A.

The Docker test also never proved a probe succeeded. Its `scrape_timeout = "500ms"` equals the
exporter's default `probe_timeout_offset`, and the probe gets the scrape timeout minus the offset, so
every probe failed with status 0. `MimirMetricsTest` only checks names and non-empty values, so it
passed anyway. #7339 uses a 1s scrape timeout and asserts `probe_success` and the status code for a
healthy route and a 500 route. This is item 3 of the definition of done again: check what the helper
actually proves, not just what it lists.

**P. Filter log assertions server-side.** `loki.QueryLogs` fetches everything for a test name with
`limit: 1000`, newest first, then filters client-side. Components that emit continuously push early
entries out of that window, so an assertion on something emitted once at startup fails
*intermittently, and more often with a longer timeout*. `QueryLogsPresent` folds each matcher's
labels into the LogQL selector instead, which is what the Docker test did via `LogQuery`. If you add
a log assertion, put the distinguishing label in the selector.

Also use `assert` rather than `require` inside a loop over matchers. With `require`, the first
failure aborts the attempt and the remaining matchers are never evaluated, which hides half the
picture when a test fails.

**Q. Do B10 before B9.** `deps.AlloyOtel` runs `alloy otel --config=...` and requires both
`CollectorConfigPath` and `AlloyConfigPath`, which is exactly B10's shape, and `metamonitor-otel`
already uses it. B9's Docker test runs `entrypoint: ["/bin/otelcol", ...]`, a different binary, with
a collector config that has no alloyengine extension. So B9 additionally needs `AlloyConfigPath`
made optional and a way to select the `/bin/otelcol` entrypoint, or an explicit decision that
`alloy otel` is a faithful enough stand-in.

Both need an `otel-gen` fixture image, which is mechanical: a `Makefile` target mirroring
`prom-gen-image`, two one-line additions in `integration-tests/k8s/runner/main.go` (`maybeBuildImages`
and `loadImages` both hardcode `[]string{cfg.alloyImage, promGenImage}`), and a dep mirroring
`deps/prom_gen.go` with `OTEL_EXPORTER_ENDPOINT` in its manifest. B11 needs it too, so B10 pays for
all three.

B10 (#7524) also gave `alloy-otel.yaml` a Service on port 4318, so `otel-gen` can reach an OTLP
receiver in the config under test. B9 can reuse it once `deps.AlloyOtel` can run `/bin/otelcol`.

**R. `loki-cloudflare` needed a real `api_url` argument.** The first audit counted seven test
functions and assumed the intake was covered, but every `tailer_test.go` test replaces `getClient`
with a fake, and none builds the component. The component's only URL override was
`ALLOY_CLOUDFLARE_API_URL`, an undocumented environment variable that #6089 added just for the Docker
test. A pipeline test could not set it, and the variable is process-wide and ignores config
reloads.

#7343 went through three shapes. A client-only test left the component untested. A `componenttest`
test fixed that but still needed the variable. Review (Piotr, Kalle) settled on the third: #7353
adds `api_url` as a documented argument that applies on reload, and removes the variable, along with
`TestComponent` for the request, window, cursor and reload. #7343 then becomes a plain YAML test with
`mocks.http`. Client-level tests are left to #7317, which rewrites the client and will need
rebasing onto `api_url`.

Lessons for later audits:

- A test count says nothing about what is faked. Check whether unit tests reach the real client or
  a test double.
- A test-only hook, such as an environment variable or a package-level variable swapped in tests,
  is often a missing user-facing argument. Ask whether users would want it before working around it.
- When a Docker test is replaced by a unit test, the replacement should still run the full
  component, as `componenttest` allows.
- Check open PRs touching the same component before adding tests to it.

**S. `prom-enrich` needed no new capability.** The plan had A6 paying for C1 `inputs.prometheus`.
Two `prometheus.exporter.static` components and a scrape produce the same composition: scraped
series carry the exporter's component ID as `instance`, so one exporter matches an enrich target and
the other does not. The enrich targets are inlined instead of read through `discovery.file`. This
also covers more than C1 would have. The scrape sends metadata with `honor_metadata = true`, and the
sink keys metadata by the full label set, so the test proves enrich's metadata hook applies the
enrichment. `TestEnricher` only drives the float `Append` path.

Lesson: before building a capability, check whether existing components already express the input.

## Follow-ups

Found while doing this work. None belong inside a test migration, so each wants its own pull
request.

| Item | Why | Size |
| --- | --- | --- |
| Track dependencies before `Install` in `harness.AddDependency` | `AddDependency` only records a dep after `Install` returns nil, so any error leaks the applied manifests into the shared cluster. `mimir`, `loki`, `mssql`, `redis` and `blackbox-exporter` all still have this. The Alloy, MySQL and Postgres deps work around it by calling `Cleanup()` on each error path, which is the same fix repeated five more times. Fixing the harness removes the need for the workaround everywhere. Merged in #7901. | small |
| Escape interpolated values in `deps/mimir.go` queries | `QueryMetrics`, `QueryPositive` and `QueryHistograms` build PromQL by string concatenation, so a metric or test name containing a quote produces a malformed query and a confusing parse error. `deps/loki.go` now uses `strconv.Quote`; do the same here. Merged in #7908. | small |
| Pin the k8s manifest images | The Docker compose pinned digests, the k8s manifests use mutable tags. Pinning is only safe once renovate can maintain it, and `.github/renovate.json5` configures no `kubernetes` manager. So: add that manager with a pattern covering `integration-tests/k8s/deps/manifests/*.yaml`, set `pinDigests: true`, and pin every third-party image together. `prom-gen` is built locally and needs no pin. Merged in #7910. | medium |
| Rename the `Query*` assertion methods | `mimir.QueryMetrics`, `QueryPositive`, `QueryMetadata`, `QueryHistograms`, `QueryMetricWithLabelsPresent` and `loki.QueryLogs`, `QueryLogsPresent`, `QueryLabelsNotIndexed` all assert and fail the test. The `Query` prefix suggests they return data, which is how the sample-data assertions came to be dropped from the first version of #7215. Rename to `Assert*`, naming what each checks: `AssertMetricNames`, `AssertSamplesPositive`, `AssertMetadata`, `AssertHistograms`, `AssertLogCounts`, `AssertLogsPresent`, `AssertLabelsNotIndexed`. Merged in #7918. | small |
| Let the assertion helpers take a callback | `QueryHistograms` already takes `func(c *assert.CollectT, sample HistogramSample)` and that shape has proved much better: the caller decides what to check, and the helper only owns the query and the retry. The others bake their checks in, which is why `QueryPositive` cannot express "this metric is legitimately zero" and why `redis` needed two different metric lists. Give the sample, metadata and log helpers the same treatment, keeping the current fixed-assertion forms as thin wrappers where they read well. Merged in #7918. | medium |

| Fail loudly on unhealthy components in the pipeline harness | `harness.NewAlloy` waits for load but never checks component health, so a component that cannot bind its port shows up as an assertion timeout rather than its real error. See note A. Not planned. | small |
| Opt-in `hold_for` on pipeline test assertions | `Alloy.Assert` returns on the first poll where every assertion passes, so an exact `count` cannot see entries that arrive afterwards, such as a regression that sends duplicates. Add an optional `assert.hold_for` duration: once all assertions pass, they must keep passing for that long. Opt-in per test, not a default, so tests that do not need it stay fast. Low priority, agreed with Piotr: many regressions can slip through silently, and this closes only one of them. Not planned. | small |
| Reject unknown fields in pipeline test YAML | `TestPipelines` decodes `test.yaml` with plain `yaml.Unmarshal`, so a misspelled or unsupported field is silently ignored. On A10, a branch without `inputs.http` sent no requests and failed only as "0 entries" after the 30s timeout. Decode with `KnownFields(true)` so the test fails at once and names the field. Not planned. | small |
| Investigate lines lost when `loki.source.file` tails a deleted file | Under the delete strategy in `TestFileRotation` (#7488), the last one or two lines written just before the file is deleted were sometimes never read: 599 of 600 across 15 runs. The `tail` package's "deleted while reading" test expects them to be read. Tracked in #7372: the component drops a file mid-read when its target disappears. The test allows up to 5 lost lines under `delete`, marked `FIXME(#7372)`; set it back to 0 once fixed. Merged in #7661. | medium |
| Bound the HTTP client in `loki-source-api`'s push helpers | `pushJSON` and `pushProto` use `http.Post` and `http.DefaultClient`, which have no timeout, so a stalled port-forward hangs until the test timeout. `graphql` already uses a 5s client. Not planned. | small |

The two `Query*` items are related and worth doing together, since renaming and re-shaping the same
methods twice is wasted churn.

## After tracks A and B

The compose file on main runs `loki`, `mimir` and `tempo`. #7638 deleted `kafka-gen` and #7654 `kafka`.
`redis`, `mysql`, `postgres`, `prom-gen` and `snmp-simulator` (#7606) have already gone with their
tests.

Once tracks A and B are done, these have no consumer left, so delete them and their config
directories: `kafka`, and its wait in `integration-tests/docker/main.go`. Done in #7654.

`prom-gen` is different. #7355 deletes its compose service, because `prom-enrich` was its last Docker
consumer, but the fixture itself stays. The k8s tests `prometheus-write-paths` and
`prometheus-operator` use it through `deps.PromGen`, and the k8s runner and workflow build it with
`make prom-gen-image`. #7356 moves its source from `integration-tests/docker/configs/prom-gen` to
`integration-tests/k8s/fixtures/prom-gen`. The first version of this section said to delete it; a
repo-wide search before deleting caught that. `otel-gen` followed the same path in B10 (#7524): its source moved to
`integration-tests/k8s/fixtures/otel-gen`, and B9 (#7532) and B11 (#7600) moved off Docker onto it.

`mimir`, `loki` and `tempo` must stay. The tests in tracks C and D still use them.

The `logpullmock` fixture under `tests/loki-cloudflare` goes away with A14, replaced by a `mocks.http` stub. See note R.

## Risk to watch

Track A removes load from CI, because pipeline tests run in process on every pull request and need
no cluster. Track B adds load. The k8s harness installs every dependency once per test package, at
about 20 seconds per dependency. There are 18 k8s test packages on main, including the `sql_server` one added outside this plan in
#7467, and CI runs two shards.

Watch the wall-clock time as track B lands. When it grows too far, promote Mimir and Loki to
install-once cluster fixtures. The k8s README already plans for this. Raising the shard count alone
does not help, because it multiplies the fixed cluster setup and image load cost per shard.
