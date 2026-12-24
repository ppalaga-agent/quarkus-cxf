# Security and Vulnerability Disclosure Policies

Quarkus CXF is Quarkiverse project covered by all applicable provisions of 
[Quarkus Security and Vulnerability Disclosure Policies](https://quarkus.io/security/).

If any statement in this document conflicts with the Quarkus Security and Vulnerability Disclosure Policies, the Quarkus policies take precedence.

## Supported versions

Security fixes are released for the latest `major.minor` version and for the LTS streams that are still maintained.

Any given `major.minor` LTS stream of Quarkus CXF depends on the same `major.minor` LTS stream of Quarkus.
The support spans of Quarkus CXF LTS streams are the same as the support spans of the corresponding Quarkus LTS streams.
The support spans of both Quarkus CXF and Quarkus are available at 
[Quarkus Releases](https://quarkus.io/releases/) page.

[Quarkus CXF release notes](https://docs.quarkiverse.io/quarkus-cxf/dev/release-notes/index.html) page 
lists all releases together with the versions of Quarkus Platform and CXF they are built with.

## Reporting security issues

:warning: Do not report security issues through public GitHub issues, discussions, pull requests or chat channels.

Please report any security issues you find to:

    security at quarkus.io

Anyone can post to this list.
Its subscribers are trusted individuals from the Quarkus community who handle reported issues in confidence.
Currently, the security response teams of the following distributions are also subscribed and will respond to your report:

* [Red Hat](https://access.redhat.com/security/team/contact/)

You do not need to sign anything to report an issue to us.
We do not require a non-disclosure agreement, and reporting does not depend on accepting any terms and conditions.

If you are not sure whether something is a security issue, report it privately anyway.
We would rather triage a borderline report than see it disclosed publicly by mistake.

### What to include in your report

A good report lets us confirm the issue quickly.
Please include:

1. **The affected versions.** An exact Quarkus CXF version (for example `3.27.1`), or a commit ID for unreleased code. 
   "The latest version" is not enough.
2. **The affected component.** The Quarkus extension or Quarkus CXF extension and the module, class or endpoint 
   when you know it.
3. **A description of the problem** and the conditions needed to trigger it: configuration, enabled extensions, 
   launch mode (production, dev mode, test), JVM or native, operating system and platform when relevant.
4. **A working reproducer.** We do not assess a report without one. See [Reproducer requirement](#reproducer-requirement).
5. **The impact** you observed, and how an attacker could exploit it. Please stick to what you were able to demonstrate.

These are welcome but optional:

* The suspected root cause (files, methods).
* A proposed fix or a mitigation. Please send it with the report, not as a public pull request.
* How you would like to be credited, and any embargo or disclosure date you need.

Please send separate reports for unrelated issues, and stay available to answer our questions and test fixes.
If we cannot run your reproducer, or it does not show the issue, we tell you.
We close the report if you do not respond within 14 days.

### Reproducer requirement

We start assessing a report only once it includes a reproducer that demonstrates the issue.
Without one, we ask for it and do not treat the report as a vulnerability.
If no reproducer arrives within 14 days, we close the report.

A valid reproducer:

* **Runs on a specific version.** It targets the Quarkus CXF version stated in the report. 
  We prioritize issues that reproduce on a supported version or a recent commit on `main`. 
  An issue that only reproduces on an End-of-Life version still gets a CVE, but is unlikely to be fixed.
* **Is source code.** A minimal Quarkus application, a test case, or a script, sent as a private Git repository, 
  a zip of the sources, or a patch. We do not run binaries, container images, or obfuscated code.
* **States its configuration.** It uses the default configuration, or lists every non-default property, extension, 
  and environment setting it needs.
* **Comes with exact steps.** The commands, requests, or payloads that trigger the issue, 
  plus the result you observed (logs, stack trace, response) and the result you expected.
* **Shows the impact you claim.** If you report remote code execution, the reproducer executes code. 
  If you report a denial of service, it exhausts the resource with a realistic amount of traffic. 
  If you report an authorization bypass, it reaches the protected resource.

The following are not reproducers: a description of a code path, a static analysis or scanner finding, 
a fuzzer crash with no input that triggers it, or a theoretical attack scenario.

If you cannot share a reproducer, for example because the issue needs infrastructure you cannot give us, 
say so in the report and explain how you confirmed the issue. We decide case by case whether to go ahead.

### Reports produced with AI tools

We welcome reports from researchers who use AI tools to find bugs.
We also receive a growing number of AI-generated reports that are long, speculative about impact, or describe issues 
that do not exist.
Triaging them takes time away from real vulnerabilities.
If you use AI to find or write up an issue, you must:

* **Run the reproducer yourself** against a specific Quarkus version before you send the report. 
  We close AI-assisted reports whose reproducer does not run or does not show the issue, without further analysis.
* **Say that AI tools were used**, and for which part (discovery, analysis, write-up, reproducer, fix).
* **Keep the report short and factual.** Lead with a one-paragraph summary, then the items listed above.
  Please do not include speculative severity scores or attack scenarios you have not demonstrated.
* **Test any fix you propose.** It must compile and pass the existing tests.
* **Stay available.** A human must be able to answer our questions.

We may close reports that do not follow these rules without further analysis.

Using AI tools does not change how we handle a report: it stays confidential and follows the same coordinated 
disclosure process as any other report.

## What qualifies as a security issue

A security issue is a bug that an attacker can exploit to harm the confidentiality, integrity, 
or availability of a Quarkus application, or to bypass a security policy that Quarkus implements or documents.

Examples include:

* Remote code execution, injection, deserialization, or path traversal.
* Authentication or authorization bypass, including in OIDC, JWT, security annotations, or HTTP permission policies.
* Leakage of secrets, credentials, tokens, or other users' data.
* **Denial of service caused by resource exhaustion that an attacker can trigger with a reasonable amount of traffic.** 
  This includes `OutOfMemoryError`, memory leaks, thread or connection exhaustion, unbounded buffering, 
  excessive CPU use (for example, catastrophic regular expressions or hash collisions), 
  and missing limits on request size, header count, or decompression. 
  A memory leak that a remote client can trigger is a security issue, not just a performance bug.
* Insecure default configuration, meaning a default that is dangerous, surprising, or not documented as insecure.
* Development-time features (Dev UI, Dev Services, dev mode, the remote dev mode) that someone other 
  than the developer can reach or abuse, for example from a malicious web page or another machine on the network.

The following are generally **not** considered security issues in Quarkus:

* Vulnerabilities in a third-party dependency (Netty, Vert.x, Hibernate, Jackson, etc.) 
  that Quarkus does not make exploitable. Please report them to the upstream project 
  (see [Ecosystem](#ecosystem)). Updating a dependency to fix an upstream CVE does not create a new Quarkus CVE.
* Problems that only occur after an authorized user explicitly configures Quarkus in a documented, insecure way, 
  for example by disabling TLS verification or exposing dev mode publicly.
* Volumetric denial of service (flooding a service with traffic) when Quarkus provides and enables reasonable limits.
* Reports without a working reproducer (see [Reproducer requirement](#reproducer-requirement)), 
  including scanner output that only lists a dependency version.
* Issues that require physical access to the host, or prior full control of the application or its configuration.
* Code that is deliberately insecure, such as test fixtures, examples, and quickstarts
  that are not meant to run in production.

When in doubt, report it privately.

### Ecosystem

Quarkus CXF is made on top of many extensions and libraries (like Eclipse Vert.x, Netty, Apache CXF, Apache WSS4J
and more), most of which are not under the direct responsibility of the Quarkus or Quarkus CXF teams.
If you find a security bug that may be rooted in one of these libraries, you should report it to them directly.

## Threat model

What Quarkus CXF treats as in scope and out of scope,
which security properties it provides and which it disclaims,
its defaults, the adversary model and the way reports and tool findings are triaged
are documented in [THREAT_MODEL.md](./THREAT_MODEL.md).

Quarkus CXF is an integration layer between Quarkus and Apache CXF.
The threat model therefore delegates message-level security to the threat models of Apache CXF and Apache WSS4J
and covers itself whatever Quarkus CXF configures, defaults, replaces or adds.
Many properties depend on how the application is configured.
The sections on integrator responsibilities and on known non-findings are the best starting points
before reporting an issue.
