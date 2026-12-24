# Threat Model — Quarkus CXF

## §1 Header

- **Project:** Quarkus CXF — a set of Quarkus extensions for developing SOAP services and SOAP clients
  with Apache CXF, in JVM mode and as GraalVM native executables *(documented — `README.md`, `AGENTS.md`)*.
- **Scope:** the extensions under `extensions/` of `quarkiverse/quarkus-cxf`, including their build-time parts.
- **Upstream models this document delegates to**, pinned to the versions Quarkus CXF is built with:
  - [Apache CXF `THREAT_MODEL.md` at `cxf-4.2.5`](https://github.com/apache/cxf/blob/cxf-4.2.5/THREAT_MODEL.md),
    referred to as *CXF-TM* below.
  - [Apache WSS4J `THREAT-MODEL.md` at `wss4j-4.0.3`](https://github.com/apache/ws-wss4j/blob/wss4j-4.0.3/THREAT-MODEL.md),
    referred to as *WSS4J-TM* below.
  - Both upstream documents are drafts themselves.
    Section numbers may shift, therefore references always name the section title too.
- **Version binding:** this model is versioned with the project.
  A report against release *N* is triaged against the model as it stood at *N*.
  The pinned upstream links are updated together with `cxf.version` and `wss4j.version`.
- **Reporting cross-reference:** violations of a §8 property are reported privately as described in
  [SECURITY.md](./SECURITY.md).
  Findings that fall under §3, §9 or §11a are closed citing this document.
- **Provenance legend:**
  *(documented)* = drawn from the sources, tests or documentation of this repository, with a citation;
  *(maintainer)* = stated by a Quarkus CXF maintainer;
  *(inferred)* = derived from code structure or from upstream sources, awaiting ratification through §14.
- **Draft confidence:** about 25 documented / 0 maintainer / 8 inferred, counted by tags;
  the rows of the §5a table share one tag.

**Framing note that governs the whole model:**
Quarkus CXF is an integration layer between two frameworks, not a deployed application.
Every claim in this document therefore falls into one of three layers.

1. **Delegated:** behaviour that Quarkus CXF passes through to CXF, WSS4J or Quarkus unchanged.
   This model points to the upstream model and does not restate it.
2. **Owned:** whatever Quarkus CXF configures, defaults, replaces or adds.
   This includes every default value, even one that merely inherits the upstream default.
3. **Integrator:** whatever the application developer or the deployer chooses.
   See §10.

## §2 Scope and intended use

Primary intended use *(documented — `AGENTS.md`, project mission)*:
a library that an application developer adds to a Quarkus application to expose SOAP services over HTTP
and to call remote SOAP services.

Caller roles:

- **Service client (untrusted):** any peer that can send an HTTP request to a path under `quarkus.cxf.path`.
- **Authenticated client:** a client whose transport credential or WS-Security token was validated
  by the mechanisms the integrator configured.
- **Remote service (untrusted):** the SOAP service, Security Token Service or redirect target
  that a Quarkus CXF client talks to.
- **Integrator (developer or deployer):** writes the application, its configuration and its build.
  **Trusted; out of model as an adversary (§3).**

**Component-family table:**

| Family | Entry point | Layer | In model? |
| --- | --- | --- | --- |
| Service transport | Vert.x route → `CxfHandler` → CXF `ServletController` | Owned | **Yes** |
| SOAP message pipeline | CXF interceptor chain, StAX parsing, JAXB | Delegated to CXF-TM; defaults owned | **Yes** |
| Client transport | `VertxHttpClientHTTPConduit` (default) | Owned | **Yes** |
| Client transport, legacy | `URLConnectionHTTPConduit` | Delegated to CXF-TM; wiring owned | **Yes** |
| TLS and proxy wiring | Quarkus TLS registry and proxy registry, referenced by name | Wiring owned; registries are Quarkus' | **Yes** |
| Configuration mapping | `quarkus.cxf.*` options → CXF properties | Owned | **Yes** |
| WS-Security | `quarkus-cxf-rt-ws-security` | Delegated to WSS4J-TM and CXF-TM; option mapping and defaults owned | **Yes** |
| Security Token Service | `quarkus-cxf-services-sts` | Delegated to CXF-TM | **Yes** |
| WS-ReliableMessaging, WS-Addressing | `quarkus-cxf-rt-ws-rm`, core | Delegated to CXF-TM; decoupled endpoint defaults owned | **Yes** |
| Message logging | `quarkus.cxf.logging.*` | Delegated to CXF; option mapping owned | **Yes** |
| Metrics, tracing, management | `quarkus-cxf-rt-features-metrics`, `quarkus-cxf-integration-tracing-opentelemetry`, `quarkus-cxf-rt-management` | Wiring owned | **Yes** |
| Native image support | reflection registration, substitutions under `graal/` packages | Owned | **Yes** |
| Build-time code generation | `wsdl2java`, `java2ws`, `quarkus-cxf-xjc-plugins`, `quarkus-cxf-jaxb-plugins` | Owned | **Yes**, with trusted input (§6) |
| Dev UI | `CxfJsonRPCService` | Owned | Dev mode only (§3) |
| Tests and tooling | `integration-tests/`, `perf-tests/`, `test-util-parent/`, `docs/` | — | No → §3 |

## §3 Out of scope (explicit non-goals)

- **The integrator as adversary**, and any insecurity that is purely a misconfiguration,
  such as exposing an endpoint without authentication or disabling hostname verification.
  The same boundary is drawn by CXF-TM §3 "Out of scope".
- **Internals of upstream projects:** CXF, WSS4J, Santuario, Woodstox, JAXB, Quarkus, Vert.x, Netty,
  the JDK and GraalVM or Mandrel.
  A flaw there is reported upstream (§13 `UPSTREAM`),
  unless Quarkus CXF makes it reachable through its own wiring or defaults.
- **CXF functionality that Quarkus CXF does not support:**
  JAX-RS, `cxf-fediz`, and configuration through Spring, Blueprint or `cxf.xml`.
  The corresponding parts of CXF-TM do not apply.
- **Application business logic** running behind a service endpoint or in front of a client.
- **Dev mode and test mode exposed to an untrusted network.**
  Dev UI is built only in dev mode *(documented — `DevUIProcessor`, `@BuildStep(onlyIf = IsDevelopment.class)`)*.
- **A compromised build environment or artifact repository.**
- **`integration-tests/`, `perf-tests/`, `test-util-parent/` and documentation examples.**
  They contain deliberately weak fixtures, such as test key stores and passwords.

## §4 Trust boundaries and data flow

Bytes received from the network are untrusted until the mechanisms configured by the integrator have processed them.
Quarkus CXF adds two boundaries of its own to the ones of CXF-TM §4 "Trust boundaries and data flow":
the adaptation between Vert.x and CXF on the service side, and the Vert.x based conduit on the client side.

Service side:

1. **Network → Quarkus HTTP server.**
   TLS, HTTP limits and HTTP authentication mechanisms are Quarkus' *(delegated)*.
2. **Vert.x route → `CxfHandler`.**
   One blocking route is registered for `quarkus.cxf.path`, `/services` by default
   *(documented — `CxfEndpointImplementationProcessor`)*.
   The handler activates the CDI request context, associates the `SecurityIdentity` established by Quarkus
   with the request and adapts the request to the Servlet API *(documented — `CxfHandler.process()`)*.
3. **`CxfHandler` → CXF `ServletController`.**
   The request is routed to the service list page, to a WSDL or schema document,
   or to the interceptor chain of an endpoint.
   From here on, transitions 1 to 3 of CXF-TM §4 apply *(delegated)*.
4. **Interceptor chain → service bean.**
   Quarkus Security annotations on the service bean are enforced by CDI interceptors *(delegated to Quarkus)*.

Client side:

5. **Application → CXF client proxy → conduit → remote service.**
   Everything received from the remote service is untrusted:
   status code, headers including `Location` and `WWW-Authenticate`, and the body.
6. **Client → WSDL URL.**
   If `quarkus.cxf.client."client-name".wsdl` is a URL, the WSDL and its imports are fetched at run time.
7. **Client → Security Token Service**, if `security.sts.client.*` is configured.

Build time:

8. **Source tree → `wsdl2java`, `java2ws` and the XJC plugins.**
   WSDL, XSD and binding files are parsed and Java sources or WSDL documents are generated.

**Reachability preconditions:**
a finding is in model on the service side if it is reachable from an untrusted request
before the authentication boundary configured by the integrator.
A finding on the client side is in model if a remote service can trigger it in a default client configuration.
A finding that requires a non-default option is `OUT-OF-MODEL: non-default-build`,
unless §8 claims the property for that option.

## §5 Assumptions about the environment

- **Runtime:** a JVM or a native executable, with the Quarkus HTTP server hosting the service endpoints
  *(documented)*.
- **Keys and trust:** key stores and trust stores are supplied by the integrator
  through the Quarkus TLS registry *(documented — user guide, "SSL, TLS and HTTPS")*.
- **Reverse proxies:** `X-Forwarded-*` headers are honored only as far as `quarkus.http.proxy.*` allows
  *(documented — user guide, "Running behind a reverse proxy")*.
- **File system:** the temporary directory is writable only by the application user.
  Request bodies kept for retransmission are written there when they exceed `quarkus.cxf.retransmit-cache.threshold`
  *(documented — configuration reference)*.
- **What Quarkus CXF does to its host:**
  - It opens no listening socket of its own; it registers a route on the Quarkus HTTP server *(documented)*.
  - It opens outbound HTTP connections to configured client addresses and WSDL URLs,
    and, only when enabled, to redirect targets and WS-Addressing reply addresses *(documented)*.
  - It sets the system properties `org.apache.cxf.ws.addressing.decoupled.enabled` and
    `org.apache.cxf.ws.addressing.decoupled.allowedSchemes` at startup
    and refuses to start if they were set externally *(documented — `CXFRecorder`)*.
  - It is not assumed to spawn processes or to read files other than configured resources *(inferred)*.

## §5a Build-time and configuration variants

The security envelope is set by configuration.
The defaults below are the ones this model is bound to.
Unless noted otherwise, their provenance is *(documented — configuration reference under
`docs/modules/ROOT/pages/reference/extensions/`)*.

| Knob | Default | Effect of the default |
| --- | --- | --- |
| StAX parser, CXF `org.apache.cxf.stax.*` system properties | DTDs and external entities off; depth 100, 50000 children per element, 500 attributes per element, 64K characters per attribute, 128M characters per text node | Secure XML parsing; Woodstox is always present, because `quarkus-cxf` depends on `quarkus-cxf-woodstox` *(inferred — CXF `StaxUtils`; not covered by a test in this repository)* |
| `quarkus.http.limits.max-body-size` (Quarkus) | 10 MiB | Larger SOAP requests are rejected with HTTP 413; a request body stalled for 10 seconds is aborted *(documented — user guide, "HTTP/3 for SOAP services")* |
| `quarkus.cxf.endpoint.addressing.decoupled.enabled` | `false` | Non-anonymous `wsa:ReplyTo` and `wsa:FaultTo` are answered with a `DestinationUnreachable` fault |
| `quarkus.cxf.endpoint.addressing.decoupled.allowed-schemes` | `http://,https://` | Narrower than plain CXF |
| `quarkus.cxf.client."client-name".auto-redirect` | `false` | Redirects are not followed |
| `…max-retransmits`, `…max-same-uri`, `…redirect-relative-uri` | `-1`, `0`, `false` | With redirects enabled: unlimited hops, but loops and relative `Location` values are rejected |
| `quarkus.cxf.client.tls-configuration-name` | `javax.net.ssl` | Clients trust the JDK trust store |
| `quarkus.cxf.client."client-name".hostname-verifier` | unset | Host names are verified *(inferred for the Vert.x conduit, which delegates to the Quarkus TLS registry)* |
| `quarkus.cxf.http-conduit-factory` | `VertxHttpClientHTTPConduitFactory` | Clients use the Vert.x HTTP client |
| `quarkus.cxf.logging.enabled-for` | `none` | No payload logging |
| `…logging.sensitive-element-names`, `…logging.sensitive-protocol-header-names` | empty | Nothing is masked once logging is enabled |
| `…schema-validation.enabled-for` | unset | No XML Schema validation |
| `…security.return.security.error` | `false` | Only a generic security error is returned to the peer |
| `…security.is-bsp-compliant`, `…security.validate.token`, `…security.username-token.always.encrypted` | `true` | WSS4J-TM §8 properties are not relaxed |
| `…security.enable.nonce.cache`, `…security.enable.timestamp.cache` | on for message recipients | Replay protection, if the respective policy or action is configured |
| `…security.timestamp.timeToLive`, `…security.usernametoken.timeToLive` | `300` seconds, with 60 seconds allowed in the future | Freshness window |
| `…security.enable-unsigned-saml-assertion-principal` | `false` | Unsigned SAML assertions do not establish a principal |
| Service list page and `?wsdl` | served | Public metadata; Quarkus CXF has no option to hide them (§9) |
| JVM or native executable | — | The same model applies to both *(inferred)* |

## §6 Assumptions about inputs

| Entry point | Parameter | Attacker-controllable? | Enforced by |
| --- | --- | --- | --- |
| Service endpoint | request line, HTTP headers, SOAP envelope, attachments | **yes** | Quarkus HTTP limits; CXF parser limits; integrator's policy |
| Service list page, `?wsdl`, `?xsd` | path and query | **yes**, read only | Quarkus HTTP permissions, if the integrator restricts the path |
| `X-Forwarded-*`, `Forwarded` headers | header values | **yes** | honored only if `quarkus.http.proxy.*` enables them |
| WS-Addressing headers | `ReplyTo`, `FaultTo` | **yes** | rejected by default (§5a) |
| WS-Security headers | signatures, tokens, timestamps | **yes** | WSS4J-TM §6 "Assumptions about inputs" |
| Client conduit | response status, headers, body, `Location`, `WWW-Authenticate` | by the **remote service** | CXF parser limits; redirect options |
| Client WSDL URL | WSDL and imported documents | by the **remote service** | integrator chooses the URL; TLS |
| Configuration | `application.properties`, environment variables, system properties | **no — trusted** | never sourced from a request |
| CDI beans | interceptors, features, handlers, callback handlers, hostname verifiers | **no — trusted** | application code |
| Build-time input | WSDL, XSD and binding files, `additional-params` | **no — trusted** | part of the application sources |
| Dev UI | JSON-RPC calls | dev mode only | out of scope (§3) |

## §7 Adversary model

The adversary model of CXF-TM §7 "Adversary model" applies, without its JAX-RS parts.
The actors relevant to the owned layer are:

- **Primary:** an untrusted network client of a service endpoint.
  It can send arbitrary HTTP requests, oversized or malformed XML, crafted WS-Addressing and WS-Security headers,
  and it can stall or abort connections.
- **Secondary:** a malicious or compromised remote service that a Quarkus CXF client calls.
  It can return hostile responses, redirects, authentication challenges and WSDL documents.
- **Network attacker** between a client and a service, where TLS is expected.
- **Goals:** bypass authentication or authorization, read files or reach internal hosts (XXE, SSRF),
  exhaust memory, threads, connections or disk, obtain credentials or message content,
  alter or replay a protected message.
- **Out of model:** the integrator, anyone able to change configuration or the build,
  and other users of the same host (§5).

## §8 Security properties the project provides

Message-level properties are delegated:
CXF-TM §8 "Security properties the project provides", properties 1, 2 and 5, and WSS4J-TM §8.
The properties below are the ones Quarkus CXF answers for itself.
A violation of any of them in a default or documented secure configuration is `VALID`.

1. **Upstream security properties are not weakened.**
   Quarkus CXF passes WS-Security, WS-Trust and policy configuration to CXF and WSS4J
   with defaults at least as strict as upstream, in JVM mode and in native mode *(inferred)*.
   *Symptom:* a message rejected by plain CXF is accepted by Quarkus CXF with equivalent configuration.
   *Severity:* critical.
2. **Quarkus Security is enforced on service endpoints.**
   The identity established by Quarkus HTTP authentication is the one seen by the service,
   `@RolesAllowed` and related annotations are enforced,
   and failures are mapped to HTTP 401 and 403
   *(documented — `CxfHandler`, `AuthFaultOutInterceptor`, user guide "Authentication and authorization")*.
   *Symptom:* a service method runs without the required identity or role.
   *Severity:* critical.
3. **Safe XML processing by default.**
   Inbound SOAP messages are parsed with DTDs and external entities disabled and with the limits listed in §5a
   *(inferred)*.
   *Symptom:* file disclosure, SSRF or resource exhaustion through crafted XML.
   *Severity:* critical.
4. **No outbound requests on behalf of a service client by default.**
   Decoupled WS-Addressing destinations are rejected unless explicitly enabled,
   and only `http` and `https` destinations are possible when they are enabled
   *(documented — configuration reference, `CXFRecorder`)*.
   *Symptom:* a request makes the service connect to an attacker-chosen address.
   *Severity:* high.
5. **Bounded request size.**
   The Quarkus HTTP body limit applies to SOAP requests, including attachments,
   and stalled request bodies are aborted *(documented — §5a)*.
   *Symptom:* memory or worker thread exhaustion with a reasonable amount of traffic.
   *Severity:* high.
6. **Client transport security.**
   With TLS configured, a client validates the certificate chain and the host name of the remote service.
   The legacy conduit refuses `trust-all` instead of ignoring it *(documented — `HTTPConduitSpec`)*.
   *Symptom:* a connection to a peer with an invalid or mismatching certificate succeeds.
   *Severity:* high.
7. **Clients do not follow redirects by default**,
   and redirect loops are detected when redirects are enabled
   *(documented — configuration reference, `VertxHttpClientHTTPConduit`, `RedirectTest`)*.
   *Symptom:* a default client sends a request to an address chosen by the remote service.
   *Severity:* medium.
8. **No disclosure by default.**
   Payloads are not logged, and details of security errors are not returned to the peer
   *(documented — configuration reference)*.
   *Symptom:* message content or credentials in logs, or a validation oracle in SOAP faults, with default settings.
   *Severity:* medium.
9. **No development tooling in production.**
   Dev UI code is not part of a production build *(documented — `DevUIProcessor`)*.
   *Symptom:* Dev UI JSON-RPC methods reachable in a production application.
   *Severity:* high.

## §9 Security properties the project does NOT provide

- **No security without configuration.**
  A service endpoint is anonymous and served over plain HTTP until the integrator configures TLS,
  authentication or a WS-SecurityPolicy *(documented — security guide)*.
  See also CXF-TM §9 "Security properties the project does NOT provide".
- **No confidentiality of service metadata.**
  The service list page and the WSDL of every endpoint are served to anyone who can reach `quarkus.cxf.path`.
  Quarkus CXF passes no servlet init parameters to CXF,
  so the list cannot be hidden with `hide-service-list-page` *(documented — `VertxServletConfig`)*.
- **No rate limiting, quotas or per-client throttling.**
- **No XML Schema validation by default.**
- **No masking of logged data by default.**
  Once payload logging is enabled, credentials in headers and elements are logged
  unless the integrator lists them as sensitive.
- **No restriction of redirect targets.**
  With `auto-redirect` enabled, the request headers and the body are sent again to the new location,
  which may be on another host *(inferred — `VertxHttpClientHTTPConduit.retransmit()`)*.
- **No protection of temporary files** beyond the permissions of the temporary directory.
- **No message security from WS-ReliableMessaging or WS-Addressing.**

**False friends:**

- `quarkus.cxf.client."client-name".secure-wsdl-access = true` secures nothing by itself.
  It makes the client send its credentials preemptively when fetching the WSDL.
- `@RolesAllowed` on a service protects it only if an HTTP authentication mechanism
  and an identity provider are configured.
- A `TransportBinding` policy asserts that TLS is used; it does not configure TLS.
- `hostname-verifier = AllowAllHostnameVerifier`, `quarkus.tls.*.trust-all` and
  `hostname-verification-algorithm = NONE` are test aids, not interoperability settings.
- The false friends of CXF-TM §9 about `UsernameToken`, signature coverage and WS-RM apply unchanged.

## §10 Downstream (integrator) responsibilities

The responsibilities of CXF-TM §10 "Downstream (integrator) responsibilities" apply, except for JAX-RS.
In terms of Quarkus CXF, the integrator has to:

- **Enable TLS** on the Quarkus HTTP server and give every client a TLS configuration that fits its remote service.
  See [SSL, TLS and HTTPS](https://docs.quarkiverse.io/quarkus-cxf/dev/user-guide/ssl-tls-https.html).
- **Authenticate and authorize** service calls with Quarkus Security or with a WS-SecurityPolicy.
  See [Secure SOAP services and clients](https://docs.quarkiverse.io/quarkus-cxf/dev/security-guide/index.html).
- **Restrict access to the WSDL and the service list** with Quarkus HTTP permissions or network controls,
  if the contract is confidential.
- **Keep the XML parser limits** and set `quarkus.http.limits.max-body-size` to what the services really need.
- **Leave decoupled WS-Addressing destinations disabled**, or restrict egress at the network level when enabling them.
- **Enable `auto-redirect` only for trusted remote services**, and set `max-retransmits`.
- **List sensitive elements and headers** before enabling payload logging, and protect the logs.
- **Protect secrets in configuration**: passwords, tokens, key stores and the temporary directory.
- **Treat responses of remote services as untrusted** in application code.
- **Keep dev mode off untrusted networks.**
- **Stay on a supported version**, see [SECURITY.md](./SECURITY.md).

## §11 Known misuse patterns

- Exposing a service without TLS and authentication and assuming that the framework secures it.
- Copying `AllowAllHostnameVerifier` or `trust-all` from a test into production configuration.
- Enabling `auto-redirect` for a client that sends credentials to a remote service that is not fully trusted.
- Enabling decoupled WS-Addressing destinations on a service reachable from the internet.
- Enabling payload logging in production without masking.
- Setting `security.return.security.error = true` outside of debugging.
- Raising `quarkus.http.limits.max-body-size` or the `org.apache.cxf.stax.*` limits without a matching memory budget.
- Sending a plain text `UsernameToken` without TLS.
- The misuse patterns of CXF-TM §11 "Known misuse patterns" about signature coverage apply unchanged.

## §11a Known non-findings (recurring false positives)

*(Seed list, to      be completed by the maintainers — §14.)*

- **"The endpoint has no authentication"** against code in `integration-tests/` or documentation examples (§3, §9).
- **Hard-coded passwords, self-signed certificates and key stores** under `integration-tests/` (§3).
- **A vulnerable version of a dependency** reported by a scanner,
  without a demonstration that Quarkus CXF makes the flaw reachable (§3, `UPSTREAM`).
- **XXE or XML bombs that require `org.apache.cxf.stax.allowInsecureParser`** or raised limits
  (`OUT-OF-MODEL: non-default-build`).
- **SSRF through `wsa:ReplyTo` that requires `quarkus.cxf.endpoint.addressing.decoupled.enabled = true`**.
- **The existence of `AllowAllHostnameVerifier`** as a value of an option that is unset by default.
- **The trust store password `changeit`** of the `javax.net.ssl` TLS configuration.
  It is the well-known password of the JDK trust store, which holds public certificates only.
- **Dev UI findings** that require dev mode (§3).
- **JAX-RS, Fediz or Spring configuration findings** taken over from CXF (§3).
- **A malicious WSDL processed by `wsdl2java`** at build time (§6, trusted input).
- **The WSDL or the service list being readable without authentication** (§9).

## §12 Conditions that would change this model

- A change of any default listed in §5a, here or upstream.
- An upgrade of CXF, WSS4J or Quarkus that changes a delegated property; the pinned links in §1 change with it.
- A new extension, transport, conduit or HTTP version.
- A new option that relaxes a §8 property.
- Promotion of redirects, decoupled destinations or payload logging to on by default.
- Support for a part of CXF that is excluded in §3.
- Any report that cannot be routed to a §13 disposition.

## §13 Triage dispositions

The vocabulary is the one of CXF-TM §13 "Triage dispositions", extended by `UPSTREAM`.

| Disposition | Meaning | Licensed by |
| --- | --- | --- |
| `VALID` | Violates a §8 property through an in-scope adversary and input, in a default or documented secure configuration. | §8, §6, §7 |
| `VALID-HARDENING` | No §8 property is broken, but a §11 misuse is easy enough to warrant a safer default or a guard. | §11 |
| `UPSTREAM` | The root cause is in CXF, WSS4J, Quarkus or another dependency, and Quarkus CXF neither causes nor widens it. Reported to the upstream project and tracked here only for the upgrade. | §3 |
| `OUT-OF-MODEL: trusted-input` | Requires control of configuration, application code, key stores or build input. | §6 |
| `OUT-OF-MODEL: adversary-not-in-scope` | Requires the capabilities of the integrator or of a local user. | §7, §3 |
| `OUT-OF-MODEL: unsupported-component` | Lands in tests, performance tests, documentation examples, dev mode or unsupported CXF functionality. | §3 |
| `OUT-OF-MODEL: non-default-build` | Only manifests after the integrator disabled a control or enabled an unsafe option. | §5a |
| `BY-DESIGN: property-disclaimed` | Concerns a property disclaimed in §9. | §9 |
| `KNOWN-NON-FINDING` | Matches an entry of §11a. | §11a |
| `MODEL-GAP` | Routes to none of the above; the model has to be revised. | §12 |

## §14 Open questions for the maintainers

**Wave 1 — defaults that decide between `VALID` and misconfiguration:**

1. §8 property 3 relies on CXF `StaxUtils` and on Woodstox always being present.
   Should a regression test in this repository pin DTD rejection and the parser limits, in JVM and native mode?
   The same question is open upstream as CXF-TM §14, question 1.
2. Is host name verification on for the Vert.x conduit whenever the named TLS configuration
   does not set `hostname-verification-algorithm`? Which test pins it?
3. With `auto-redirect` enabled, are `Authorization` and other credential-bearing headers
   sent to a redirect target on a different host?
   If so, should cross-host redirects drop them, or should `http.redirect.same.host.only` become a documented option?
   *Proposed:* `VALID-HARDENING`.
4. Is it acceptable that the service list page cannot be hidden?
   *Proposed:* add an option, default unchanged.
5. Does payload logging mask the `Authorization` header by default?
   *Proposed:* document the answer in the user guide, "Payload logging".

**Wave 2 — boundaries:**

6. Confirm §8 property 1: are there options whose Quarkus CXF default is weaker than the CXF or WSS4J default?
7. Confirm that `quarkus.http.auth.permission.*` policies protect the service list page and `?wsdl`
   in the same way as the endpoints.
8. Confirm that a co-tenant with access to the temporary directory is out of model (§5, §9).
9. Do `quarkus-cxf-rt-management`, the metrics and the tracing extensions expose anything
   to a remote peer beyond what Quarkus exposes for them?
10. Are replay caches adequate for clustered deployments, or is that an integrator responsibility to add to §10?

**Wave 3 — non-findings and process:**

11. Which reports do scanners and AI tools raise repeatedly that should be added to §11a?
12. Confirm the reporting channels named in [SECURITY.md](./SECURITY.md).
13. Should verified answers to wave 1 be contributed to CXF-TM §14?

