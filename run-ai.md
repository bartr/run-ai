# Run:AI Mock

- Create a Go REST service, deployable on Kubernetes, that mocks the Run:AI interfaces needed by a provider-neutral enterprise compute service.
- Include a Grafana dashboard and a webv-style synthetic load generator for observing and exercising the mock.
- This is a draft requirements inventory for review before creating the PRD, not an implementation plan or a claim of full Run:AI compatibility.
- Integration requirements describe the behavior to exercise. Proposed mock requirements describe how to simulate that behavior and remain subject to review.

## Sources and gaps

- API sources: [Run:AI REST API documentation](https://run-ai-docs.nvidia.com/api), including the endpoint definitions linked below.
- The API references reviewed are the published `latest` documentation, not a confirmed match for a specific target installation.
- Go application template: the sibling CLLM source, particularly [process lifecycle](../cllm/cllm/cmd/cllm/main.go), [CLI and configuration](../cllm/cllm/internal/config/config.go), [HTTP endpoints](../cllm/cllm/internal/httpapi/handler.go), [structured request correlation](../cllm/cllm/internal/httpapi/correlation.go), [Prometheus instrumentation](../cllm/cllm/internal/httpapi/metrics.go), and [Kubernetes deployment](../cllm/clusters/z01/cllm/deployment.yaml).
- Dashboard and synthetic-load templates: the sibling movies-bartr repository's [observability requirements](../movies-bartr/docs/spec.md), [Grafana deployment](../movies-bartr/deploy/grafana), [webv CLI](../movies-bartr/src/cmd/webv/main.go), [suite format](../movies-bartr/src/cmd/webv/suite.go), [request runner](../movies-bartr/src/cmd/webv/runner.go), and [load-generator deployment](../movies-bartr/deploy/webv).
- Confirm target environment capabilities, isolation requirements, and use-case conditions before finalizing the PRD.
- Keep customer-specific requirements, infrastructure details, credentials, and confidential source documents out of the public repository and external research requests.

## Purpose and scope

- Integration requirements:
  - Support development and testing of the Run:AI adapter used by a provider-neutral orchestrator.
  - Exercise fine-tuning and small training on Run:AI, and model hosting or inference.
  - Model a configurable synthetic Kubernetes cluster as the first-release Run:AI execution environment.
  - Preserve the boundary between the orchestrator, provisioning adapters, schedulers, and telemetry.
  - Leave approved placement selection with a person in the first release; the surrounding service records and checks that placement.
- Proposed mock requirements:
  - Run without a Run:AI installation, license, NVIDIA GPUs, cloud account, or access to external enterprise systems.
  - Simulate workload execution and resource use; do not execute submitted images, commands, model code, or data transfers.
  - Allow a client to switch between the mock and the agreed real Run:AI API using endpoint and credential configuration, without mock-specific workload payloads.
  - Implement an explicitly documented API subset rather than every Run:AI capability.
  - Clearly identify the deployment and its generated telemetry as simulated without changing compatible API response schemas.

## API compatibility

- Proposed mock requirements based on the Run:AI API definition:
  - Pin an agreed Run:AI product release and its OpenAPI definition before implementation; do not track `latest` implicitly.
  - Match the supported operations' HTTP methods, paths, request and response schemas, required fields, types, enums, defaults, nullability, and status codes.
  - Preserve API-specific identifier formats, including UUID workload and cluster identifiers, string project identifiers, and UTC timestamps.
  - Return asynchronous acceptance where defined; acceptance must not imply that a workload is already running or deleted.
  - Support each implemented list endpoint's documented filtering, sorting, search, pagination, and response envelope rather than imposing one generic list format.
  - For endpoints using the documented pagination convention, support `offset`, `limit`, default limit 50, and limit range 1 through 500; return continuation fields only as defined for that endpoint.
  - Validate malformed JSON, missing required values, invalid resource quantities, unknown references, and incompatible field combinations.
  - Match endpoint-specific error bodies and codes; do not return success for unsupported operations or ignore unsupported behavior silently.
  - Document unsupported endpoints, fields, and behaviors, including how callers receive an explicit error.
  - Keep mock scenario controls separate from the Run:AI-compatible API.

## Candidate first-release API subset

- These are verified paths from the published API definition and a proposed minimum subset. Confirm them against the chosen version and actual adapter calls before making the subset final.
- Authentication, from [API authentication](https://run-ai-docs.nvidia.com/api/getting-started/how-to-authenticate-to-the-api):
  - `POST /api/v1/token`.
  - Accept the documented `grantType`, `clientId`, and `clientSecret` client-credentials payload and return `accessToken`.
  - Accept bearer tokens on protected operations and simulate expiry, invalid credentials, and insufficient permissions.
- Cluster discovery, from [Clusters](https://run-ai-docs.nvidia.com/api/organizations/clusters):
  - `GET /api/v1/clusters`.
  - `GET /api/v1/clusters/{clusterUuid}`.
- Capacity discovery, from [Nodes](https://run-ai-docs.nvidia.com/api/organizations/nodes) and [Node Pools](https://run-ai-docs.nvidia.com/api/organizations/node-pools):
  - `GET /api/v1/clusters/{clusterUuid}/nodes`.
  - `GET /api/v1/node-pools`.
- Project onboarding and quotas, from [Projects](https://run-ai-docs.nvidia.com/api/organizations/projects):
  - `GET` and `POST /api/v1/org-unit/projects`.
  - `GET`, `PUT`, and `DELETE /api/v1/org-unit/projects/{projectId}`.
  - `PUT /api/v1/org-unit/projects/{projectId}/resources`.
  - Support the parent department and node-pool references required by the chosen contract using fixtures; add their management APIs only if the onboarding client needs them.
- Fine-tuning and small training, from [Trainings](https://run-ai-docs.nvidia.com/api/workloads/trainings):
  - `POST /api/v1/workloads/trainings`.
  - `GET` and `DELETE /api/v1/workloads/trainings/{workloadId}`.
  - `POST /api/v1/workloads/trainings/{workloadId}/suspend`.
  - `POST /api/v1/workloads/trainings/{workloadId}/resume`.
- Model hosting, from [Inferences](https://run-ai-docs.nvidia.com/api/workloads/inferences):
  - `POST /api/v1/workloads/inferences`.
  - `GET`, `PATCH`, and `DELETE /api/v1/workloads/inferences/{workloadId}`.
  - Expose simulated serving endpoints as metadata; returning real model predictions is outside the proposed scope.
- Common workload status, from [Workloads](https://run-ai-docs.nvidia.com/api/workloads/workloads):
  - `GET /api/v1/workloads`.
  - `GET /api/v1/workloads/{workloadId}`.
  - `GET /api/v1/workloads/{workloadId}/endpoints`.
- Diagnostics, from [Events](https://run-ai-docs.nvidia.com/api/workloads/events) and [Pods](https://run-ai-docs.nvidia.com/api/workloads/pods):
  - `GET /api/v1/workloads/{workloadId}/events`.
  - `GET /api/v1/workloads/{workloadId}/history`.
  - `GET /api/v1/workloads/{workloadId}/pods`.
- Utilization and metering inputs, using the corresponding workload, project, and cluster definitions:
  - `GET /api/v1/workloads/{workloadId}/metrics`.
  - `GET /api/v1/org-unit/projects/{projectId}/metrics`.
  - `GET /api/v1/clusters/{clusterUuid}/metrics`.
- Logs, from [Interacting with Workloads Using the Cluster API](https://run-ai-docs.nvidia.com/api/api-guides/interacting-with-workloads-using-the-cluster-api):
  - Provide synthetic workload logs through the selected version's documented cluster-scoped interface.
  - Do not invent a control-plane REST logs endpoint: Run:AI exposes separate `/cluster-api/` interfaces, with HTTPS log download and WebSocket log access.
  - Confirm the exact download path and whether WebSocket streaming is needed before freezing the mock contract.

## Workload lifecycle and resource behavior

- Integration requirements:
  - Exercise submission, execution status, monitoring, metering, and release.
  - Return status, logs, failures, and usage to the surrounding service.
  - Support stockout and queuing scenarios; approved quota must not be treated as available capacity.
  - Support testing the in-place recovery of a hosted model.
- Proposed mock requirements:
  - Accept the agreed training and inference fields, including `name`, `projectId`, `clusterId`, container image, command and arguments, environment references, compute, storage references, labels, and annotations.
  - Validate GPU device, portion, and memory requests according to the selected API schema; do not assume all combinations are valid.
  - Simulate asynchronous training progression through applicable Run:AI phases such as `Creating`, `Pending`, `Running`, and `Completed` or `Failed`.
  - Keep inference running until a configured failure, update, or deletion; do not complete it like a finite training job.
  - Model supported suspend, resume, update, and deletion transitions using the selected API's exact phase names, including `Stopped` rather than an invented suspended phase.
  - Return stable identifiers, submission and transition timestamps, conditions, and useful failure or pending reasons.
  - Keep list, detail, event, pod, history, and metric responses consistent with the same workload state.
  - Track requested, allocated, and available GPU, CPU, and memory separately from configured project quotas.
  - Avoid double allocation under concurrent submissions; release allocations exactly once when the simulated lifecycle requires it.
  - Keep resources released by completion, suspension, or deletion available to eligible queued work.
  - Make scheduling delays and failure outcomes reproducible and configurable through mock-only controls.
  - Define duplicate submission and repeated operation behavior from the real API contract; do not assume undocumented idempotency.
  - Preserve enough workload history and usage after release to support lifecycle verification; retention remains an open decision.

## Fixtures and test scenarios

- Integration requirements:
  - Represent configurable synthetic GPU nodes and associated NFS storage without reproducing a customer's infrastructure inventory.
  - Represent at least two use cases sharing a capacity pool while remaining isolated.
  - Support later addition of Run:AI environments, including Google Cloud, without redesigning the client interface.
- Proposed mock requirements:
  - Seed synthetic clusters, node pools, departments, projects, identities, quotas, storage references, and workload profiles from configuration.
  - Keep inventory configurable; fixture capacity must not imply that all hardware is usable or available.
  - Provide repeatable scenarios for successful fine-tuning, long-lived hosting, invalid requests, authorization denial, quota constraints, exhausted physical capacity, delayed scheduling, execution failure, and resource release.
  - Provide injected API errors, slow responses, and temporary unavailability to exercise the adapter's timeout and retry handling.
  - Include a hosted-model failure and in-place recovery scenario with configurable timing.
  - Provide an explicit, protected way to reset fixtures and state between tests.
  - Use synthetic identities, data locations, logs, and usage only; require no personal data, real credentials, or confidential datasets.

## Identity, isolation, and audit

- Integration requirements:
  - Associate each request and service action with a named person or registered non-human identity.
  - Exercise service identities, delegated requests, project authorization, auditability, and tenancy boundaries.
  - Never treat unknown entitlement or data policy as permission to proceed.
- Proposed mock requirements:
  - Simulate authorized and denied operations across projects, including denial of cross-project status, logs, and metrics access.
  - Retain caller identity and request correlation across submission, lifecycle changes, and release using agreed API-compatible metadata or headers.
  - Record audit events with actor, operation, target, time, outcome, and correlation identifier.
  - Keep credentials and tokens out of logs and fixtures committed to source control.
  - Restrict scenario configuration, reset, and fault-injection operations independently from normal workload access.
  - Support encrypted access in the Kubernetes deployment; decide whether TLS terminates at the service or ingress.
  - Treat simulated authorization and isolation as integration tests, not evidence of real infrastructure isolation, regulatory compliance, or production security approval.

## Telemetry and metering

- Integration requirements:
  - Provide inputs for GPU utilization reporting and usage records by job and user.
  - Distinguish utilization from allocation, with an explicit denominator, reporting interval, and headroom.
  - Support measurement of request-to-delivery time, failure, retry, release, fleet health, and capacity.
  - Keep service operational signals separate from workload utilization.
- Proposed mock requirements:
  - Return deterministic synthetic metric series with documented units, timestamps, sampling intervals, and aggregation semantics.
  - Model allocated-but-idle GPUs separately from busy GPUs so tests can detect allocation incorrectly reported as utilization.
  - Make workload, project, and cluster totals internally consistent over a defined time window, including released workloads where required.
  - Preserve job, user, project, and cluster attribution for downstream FinOps integration.
  - Provide service health and metrics for request volume, latency, errors, saturation, and active or queued workloads, plus structured application logs.
  - Do not present synthetic utilization, recovery timing, or cost as measured production results.
  - Leave enterprise dashboards, weekly leadership reports, rate setting, and chargeback calculation to the surrounding service unless separately approved.

## Go service and Kubernetes delivery

- Required application conventions:
  - Use the sibling CLLM Go application as the structural and operational template; adapt its service patterns without importing LLM-specific cache, token, or downstream-model behavior.
  - Keep process startup and lifecycle in `cmd`, with configuration, HTTP handling, metrics, and simulation logic in focused `internal` packages.
  - Follow CLLM's thin `main` and testable `run(args, stdout, stderr) int` pattern; keep process exit at the outermost boundary so deferred cleanup completes first.
  - Exit zero for successful help, version output, and completed graceful shutdown.
  - Log an actionable error and exit nonzero for invalid configuration or arguments, failed initialization, listener failures, fatal background-worker errors, state-storage failures that prevent correct operation, and failed or timed-out shutdown.
  - Treat ordinary API validation failures and deliberately injected workload failures as request or simulation outcomes, not reasons to terminate a healthy process.
  - Treat `http.ErrServerClosed` during intentional shutdown as expected, not as a fatal listener error.
- Shutdown and queue draining:
  - Handle Kubernetes `SIGTERM` and local interrupts through a coordinated shutdown path.
  - On shutdown, mark readiness false and pause admission of new business requests before draining; reject requests that race with draining using an explicit service-unavailable response.
  - Keep health and operational visibility available during the drain where practical; do not make liveness fail solely because shutdown is in progress.
  - Allow a bounded routing-propagation interval, then stop accepting new business connections and gracefully finish active HTTP requests.
  - Stop adding internal work, continue processing already accepted finite operations, and wait for both the accepted-operation queue and active workers to drain.
  - Track worker and queue completion explicitly; `http.Server.Shutdown` alone is not sufficient for asynchronous work outside HTTP handlers.
  - Distinguish the service-operation queue from simulated scheduler-pending workloads and long-lived inference. Shutdown must not wait for inference to end or capacity-blocked simulated jobs to run.
  - Preserve or explicitly report outstanding simulated workloads according to the agreed state-lifetime policy; never mark them completed merely to finish shutdown.
  - Use a configurable overall shutdown deadline covering routing delay, HTTP completion, queue draining, state flush, and cleanup.
  - If the deadline expires, cancel remaining service operations, close resources, log remaining queue and in-flight counts and any unfinished work, and exit nonzero rather than claim a successful drain.
  - If log streaming is implemented, explicitly terminate and clean up WebSocket or other hijacked connections; ordinary HTTP shutdown does not wait for them.
  - Stop periodic tasks and workers, flush required state, and release resources before returning from `run`.
  - Make shutdown initiation safe when triggered more than once.
- CLI and configuration:
  - Provide `-h` and `--help` with usage, supported flags, environment variables, defaults, and examples; print help without starting the server or requiring runtime dependencies.
  - Provide `--version` without starting the server; use build-time version injection and expose the same version through `GET /version` and startup logs.
  - Use Go's standard flag parsing, with documented precedence of explicit flags over environment settings over defaults for options supporting both.
  - Expose mock-relevant options for listen address or port, fixture configuration, lifecycle timing, queue and concurrency limits, shutdown timeout, and logging.
  - Validate ranges, durations, files, and incompatible settings before becoming ready; reject unknown flags and unexpected positional arguments.
  - Use service-specific environment names rather than CLLM's names, and support Kubernetes ConfigMap and Secret references without baking configuration into the image.
  - Keep help and version output script-friendly and diagnostics distinguishable; never print secrets in help defaults, errors, or resolved configuration.
- Structured logging:
  - Use Go `log/slog` with structured attributes and container stdout or stderr, following CLLM rather than ad hoc formatted logging.
  - Support configured log levels and document the selected structured encoding.
  - Log startup version and non-secret settings, readiness changes, request outcomes, queue transitions, workload transitions, failures, and shutdown completion or timeout.
  - Validate and preserve inbound `X-Request-ID` values or generate an identifier when missing or invalid; return it to the caller and propagate it through queued work and lifecycle logs.
  - Include consistent event, outcome, request identifier, route, method, status, duration, and relevant project or workload attributes without dumping sensitive request payloads.
  - Periodically log queue depth, active operations, and configured limits, following CLLM's queue-depth reporting pattern.
- Prometheus and operational endpoints:
  - Expose `GET /health`, `GET /ready`, `GET /metrics`, and `GET /version` as operational endpoints separate from the Run:AI compatibility contract.
  - Use `prometheus/client_golang`, an application-scoped registry, Go runtime and process collectors, and the standard Prometheus HTTP handler, following CLLM.
  - Export HTTP request counts, in-flight requests, duration and response-size histograms, queue depth and capacity, active-worker counts and limits, queue-wait duration, and operation outcomes.
  - Export lifecycle counters and shutdown state, drain duration, and timeout or failure outcomes; distinguish real service health from injected mock failures.
  - Use a service-specific metric prefix, documented units and histogram buckets, and bounded labels such as route template, method, status, operation, and outcome.
  - Do not label service metrics with request IDs, workload IDs, raw URL paths, or other unbounded values; keep detailed attribution in logs and the agreed usage interfaces.
  - Expose readiness only after configuration, fixtures, and required state have initialized; return unavailable while starting or draining.
  - Provide Prometheus scrape configuration and an optional ServiceMonitor example without requiring the Prometheus Operator for the base deployment.
- Kubernetes and HTTP lifecycle:
  - Configure startup, readiness, and liveness probes against the operational endpoints, using CLLM's deployment as the template.
  - Set `terminationGracePeriodSeconds` longer than the application shutdown deadline, with a documented margin and any pre-stop time included in the budget.
  - Ensure the container entrypoint delivers signals to the Go process; do not rely on Kubernetes forcibly killing the container to complete normal shutdown.
  - Configure header-read and idle timeouts and bound ordinary request processing; explicitly accommodate supported long-lived log streams rather than applying a write timeout that truncates them.
  - Use request contexts for cancellation and timeouts, while keeping accepted asynchronous operations independent of the submitter's disconnected HTTP request.
- Proposed mock requirements:
  - Deliver maintainable Go source, an API contract for the supported subset, automated tests, and a container image.
  - Provide portable Kubernetes deployment artifacts, a Service, configuration and secret references, resource requests and limits, and health probes.
  - Run as a non-root container with least-privilege permissions; simulating workloads should not require cluster-admin access or GPU devices.
  - Make listen address, fixtures, lifecycle timings, and logging configuration external to the image.
  - Handle concurrent requests safely, use bounded request handling, and shut down gracefully.
  - Define readiness in terms of initialized fixtures and usable state; expose liveness separately.
  - Make startup, configuration, and state-storage errors explicit.
  - Document state lifetime and restart behavior; choose in-memory reset or durable recovery before implementation.
  - Do not deploy multiple independent stateful replicas unless they share consistent state; replica count and high availability are unresolved.
  - Provide local run instructions, deployment and removal instructions, example API calls, supported API coverage, known deviations, and a troubleshooting runbook.

## Dashboard

- Required scope, following movies-bartr:
  - Deliver a version-controlled Grafana dashboard with automatic dashboard and Prometheus datasource provisioning; do not require manual panel creation.
  - Provide Kubernetes deployment configuration for a local demonstration stack and document how to use an existing Prometheus and Grafana installation.
  - Keep the dashboard observational; workload mutations, reset, and fault injection remain in the protected API or test tooling, not an unrestricted administrative UI.
  - Clearly label simulated workload utilization separately from the real Go service's operational performance.
- Service operations view:
  - Show request throughput, in-flight requests, error rates, and latency percentiles by route template, method, and status.
  - Show queue depth and limits, active workers and limits, queue-wait latency, readiness, drain state, and shutdown outcomes.
  - Show process CPU, memory, goroutines, and running build version using bounded build metadata.
  - Separate expected negative-test responses and injected faults from unexpected service failures where the telemetry supports that distinction.
- Simulated workload and capacity view:
  - Show workload counts and transitions by type and phase, pending reasons, completion and failure rates, and time to running.
  - Show total, usable, allocated, available, and actively utilized GPU capacity with explicit units, denominator, and reporting window.
  - Show CPU and memory allocation, project quota versus allocation, idle allocated capacity, and headroom using the agreed bounded dimensions.
  - Provide time-range and cluster or project filters only where corresponding metric series exist; do not add unbounded workload or request labels to support drill-down.
- Dashboard correctness and delivery:
  - Use histogram buckets that resolve measured mock latencies, including sub-millisecond responses where relevant, rather than producing misleading percentile charts.
  - Version dashboard queries with metric definitions; document aggregation windows and distinguish no data from zero.
  - Make synthetic test traffic visible without counting probe and scrape traffic as workload throughput.
  - Do not expose credentials in datasource configuration committed to source control; any anonymous viewer access must be explicitly restricted to a local development configuration.

## Synthetic load generator

- Required scope, following webv:
  - Deliver a separate Go CLI runnable locally and as an independently deployable Kubernetes Job for finite validation or Deployment for continuous load.
  - Use the mock's public HTTP interfaces rather than internal handlers or direct state mutation, so generated traffic exercises authentication, validation, queues, logging, and metrics.
  - Keep the generator optional and disabled by default; require an explicit target URL and an explicit choice of continuous mode.
  - Provide help and version output, repeatable or comma-separated suite files, worker concurrency, finite duration, continuous loop, inter-request delay, optional randomized scenario order, and verbose output.
  - Document concurrency and delay as load controls, not a guarantee of an exact request rate; measure and report achieved throughput.
  - Read strict YAML or JSON suites and fail explicitly on unknown fields, invalid settings, missing files, or empty suites.
  - Support HTTP methods, headers, JSON bodies, expected status and content type, and JSON response assertions needed by the supported Run:AI operations.
  - Extend the movies-bartr request-runner pattern with token acquisition, captured resource identifiers, variable substitution, bounded lifecycle polling, and cleanup.
  - Keep each stateful workflow's dependent steps ordered; randomization and concurrent workers must not shuffle create, poll, and delete steps into invalid sequences.
  - Isolate per-worker variables and generated resource names so concurrent workflows cannot overwrite or delete each other's resources.
  - Refresh or reacquire tokens as needed without logging credentials or token values.
- Built-in suites:
  - Provide a finite smoke suite covering authentication, discovery, submission, polling, diagnostics, usage retrieval, and release.
  - Provide repeatable mixed-load suites for fine-tuning, long-lived inference with bounded test holding periods, and read-heavy status or metrics polling.
  - Provide explicit negative and fault suites for invalid input, denied access, quota constraints, stockouts, delayed scheduling, and injected failures.
  - Treat an expected error response as a passed assertion, not an unexpected generator failure.
  - Keep reset and fault-injection actions opt-in, authorized, and separate from ordinary load suites.
- Results and lifecycle:
  - Report pass and fail counts, completed workflow counts, achieved request rate, latency summaries, and transport or assertion errors; distinguish HTTP acceptance latency from workload time to running and total lifecycle time.
  - Emit periodic progress and a final machine-readable summary with run configuration and timing; carry request identifiers into diagnostics without using them as Prometheus labels.
  - Return nonzero for invalid configuration, transport failures, unexpected responses, failed assertions, missed scenario deadlines, or required cleanup failures; never report success solely because the runner finished.
  - Apply configurable request and scenario deadlines and a bounded cleanup period; stop scheduling new workflows on duration expiry or termination signal.
  - Clean up resources created by that run without resetting shared fixtures or deleting unrelated workloads; explicitly report any resources left behind.
  - Define finite-duration completion and signal-interrupted outcomes separately from test failures and document their exit-code behavior.
  - Provide safe, bounded default concurrency and document how multiple generator replicas multiply total offered load.
  - Version suites and Kubernetes configuration with the service; document the deploy, start load, inspect dashboard, stop load, and cleanup workflow.
  - Do not inherit movies-specific benchmark targets or treat synthetic mock performance as real Run:AI throughput.

## Acceptance requirements

- Proposed mock acceptance:
  - The agreed client authenticates and completes project setup, fine-tuning submission, status polling, diagnostics, usage retrieval, and release using the approved Run:AI API subset.
  - A hosting scenario remains running, exposes endpoint metadata, reports usage, undergoes a simulated failure and recovery, and releases its resources on deletion.
  - Two projects share simulated capacity without unauthorized access to each other's workloads or diagnostics.
  - A quota-approved request cannot start when usable capacity is exhausted; it reports the agreed pending or failure behavior and can proceed when capacity becomes available.
  - Invalid requests, unknown resources, invalid or expired tokens, denied access, and injected service failures return contract-correct responses.
  - Concurrent submissions and retries do not corrupt state, overallocate capacity, or release resources twice.
  - Metrics distinguish allocated and utilized capacity and reconcile to the configured inventory and reporting window.
  - Resetting to the same fixtures and scenario configuration reproduces the expected lifecycle and usage results.
  - Contract tests validate supported requests and responses against the pinned API definition; integration tests cover the lifecycle and failure scenarios above.
  - The image deploys on a Kubernetes environment without GPUs, becomes ready, serves API requests, and shuts down cleanly.
  - CLI tests verify help and version succeed without starting listeners, configuration precedence is honored, and invalid options or configuration return nonzero.
  - Process-level tests verify listener and fatal worker failures produce actionable structured errors and a nonzero exit.
  - A shutdown test with active and queued finite operations verifies admission pauses, readiness becomes unavailable, accepted work drains, required state is flushed, and the process exits zero.
  - Shutdown tests verify a stuck operation exceeds the configured deadline with a nonzero exit and remaining-work diagnostics, while long-lived inference and capacity-blocked simulated jobs do not cause an indefinite wait.
  - Operational endpoint and metrics tests verify probe states, Prometheus scrape output, bounded route labels, and request identifier propagation through asynchronous work.
  - The demonstration stack provisions the dashboard and datasource automatically; a finite synthetic run produces visible request, queue, workload, and capacity signals in the appropriate views.
  - Dashboard queries match exported metrics, exclude probe and scrape traffic from workload throughput, resolve representative latency distributions, and distinguish missing data from zero.
  - Generator tests verify strict suite parsing, ordered authenticated workflows, per-worker identifier isolation, expected negative responses, bounded polling, and cleanup restricted to run-owned resources.
  - A deliberately failed assertion or unreachable target makes the generator exit nonzero; a passing finite suite exits zero with a machine-readable summary.
  - A continuous load run stops on termination without new submissions, performs bounded cleanup, and reports remaining resources and any cleanup failures.
- Production acceptance boundary:
  - A mock demonstration does not prove that a real workload completes its lifecycle on production capacity.
  - Real security sign-off, actual GPU utilization baselines, production recovery objectives, and end-to-end provisioning acceptance remain separate validations.

## Out of scope and later candidates

- Outside this mock:
  - Slurm emulation, large-training workflows on other schedulers, and Slinky behavior.
  - Replacing Run:AI or implementing a production GPU scheduler.
  - Building enterprise intake, workload manifests, a hierarchical orchestrator, a placement engine, a provisioning platform, or an enterprise identity platform.
  - Creating real clusters, provisioning cloud resources, mounting enterprise storage, moving data, or running models.
  - Full MLOps, model registries, deployment pipelines, interactive workspaces, and a production Run:AI administrative UI; the observational Grafana dashboard is in scope.
  - Proving production performance, physical tenant isolation, disaster recovery, or suitability for regulated workloads.
- Candidates for later mock extensions, only if required by later adapter scope:
  - Multiple Run:AI clusters and Google Cloud fixtures.
  - Priority and preemption, idle quota borrowing and reclamation, reservations, and richer capacity scenarios.
  - Distributed workloads, autoscaling behavior, additional asset APIs, reports, audit retrieval, and full log streaming.
  - Cross-hub failure scenarios to test the external orchestrator, without implementing placement or failover policy inside the mock.

## Decisions needed before the PRD

- Confirm the target Run:AI version, authoritative OpenAPI artifact, and exact client or adapter calls to support.
- Confirm supported fine-tuning and hosting scenarios, target environment capabilities, and isolation requirements.
- Confirm which onboarding APIs are required versus preseeded projects, departments, identities, and assets.
- Confirm required resource types and granularity, including fractional GPU and GPU-memory requests.
- Agree on lifecycle timings, queue discipline, quota and over-quota behavior, failure controls, and repeated-operation semantics.
- Decide whether logs require HTTPS download only or WebSocket streaming and whether separate cluster hostnames are needed.
- Agree on state persistence, restart recovery, retention, reset permissions, and replica topology.
- Set queue and worker bounds, routing-propagation delay, overall shutdown deadline, Kubernetes termination margin, and the disposition of unfinished simulated workloads on exit.
- Confirm authentication fidelity and whether enterprise identity integration is explicitly excluded from the mock.
- Agree on telemetry consumers, metric formulas and units, correlation conventions, and the ownership of FinOps reporting.
- Set measurable API latency, concurrency, workload-count, and resource-footprint targets; mock-specific thresholds have not yet been defined.
- Agree on dashboard layout and supported filters, standalone versus existing observability infrastructure, and local development access controls.
- Confirm generator command naming, suite schema extensions, workload mix, safe load defaults, duration and interruption semantics, and cleanup deadlines.
- Confirm Kubernetes packaging, supported development environments, delivery milestones, and ownership of contract verification against real Run:AI.

