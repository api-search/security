---
api_specs:
- filename: socket-alerts-api-openapi.yml
  format: yaml
  label: Socket Alerts API
  slug: socket-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-alerts-api-openapi.yml
- filename: socket-api-tokens-api-openapi.yml
  format: yaml
  label: Socket API Tokens API
  slug: socket-api-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-api-tokens-api-openapi.yml
- filename: socket-audit-log-api-openapi.yml
  format: yaml
  label: Socket Audit Log API
  slug: socket-audit-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-audit-log-api-openapi.yml
- filename: socket-dependencies-api-openapi.yml
  format: yaml
  label: Socket Dependencies API
  slug: socket-dependencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-dependencies-api-openapi.yml
- filename: socket-deprecated-api-openapi.yml
  format: yaml
  label: Socket Deprecated API
  slug: socket-deprecated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-deprecated-api-openapi.yml
- filename: socket-diff-scans-api-openapi.yml
  format: yaml
  label: Socket Diff Scans API
  slug: socket-diff-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-diff-scans-api-openapi.yml
- filename: socket-fixes-api-openapi.yml
  format: yaml
  label: Socket Fixes API
  slug: socket-fixes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-fixes-api-openapi.yml
- filename: socket-full-scans-api-openapi.yml
  format: yaml
  label: Socket Full Scans API
  slug: socket-full-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-full-scans-api-openapi.yml
- filename: socket-license-policy-api-openapi.yml
  format: yaml
  label: Socket License Policy API
  slug: socket-license-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-license-policy-api-openapi.yml
- filename: socket-metadata-api-openapi.yml
  format: yaml
  label: Socket Metadata API
  slug: socket-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-metadata-api-openapi.yml
- filename: socket-org-settings-api-openapi.yml
  format: yaml
  label: Socket Org Settings API
  slug: socket-org-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-org-settings-api-openapi.yml
- filename: socket-org-snapshots-api-openapi.yml
  format: yaml
  label: Socket Org Snapshots API
  slug: socket-org-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-org-snapshots-api-openapi.yml
- filename: socket-packages-api-openapi.yml
  format: yaml
  label: Socket Packages API
  slug: socket-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-packages-api-openapi.yml
- filename: socket-repo-labels-api-openapi.yml
  format: yaml
  label: Socket Repo Labels API
  slug: socket-repo-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-repo-labels-api-openapi.yml
- filename: socket-repos-api-openapi.yml
  format: yaml
  label: Socket Repos API
  slug: socket-repos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-repos-api-openapi.yml
- filename: socket-security-policy-api-openapi.yml
  format: yaml
  label: Socket Security Policy API
  slug: socket-security-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-security-policy-api-openapi.yml
- filename: socket-telemetry-api-openapi.yml
  format: yaml
  label: Socket Telemetry API
  slug: socket-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-telemetry-api-openapi.yml
- filename: socket-threat-feed-api-openapi.yml
  format: yaml
  label: Socket Threat Feed API
  slug: socket-threat-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-threat-feed-api-openapi.yml
- filename: socket-triage-api-openapi.yml
  format: yaml
  label: Socket Triage API
  slug: socket-triage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-triage-api-openapi.yml
- filename: socket-webhooks-api-openapi.yml
  format: yaml
  label: Socket Webhooks API
  slug: socket-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: socket.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - notion
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Feb  8 22:40:53 2027 GMT
  host: socket.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  3 00:01:32 2027 GMT
  host: docs.socket.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  8 21:10:54 2027 GMT
  host: api.socket.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Socket Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Socket, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Socket
provider_slug: socket
slug: socket-domain-security
source_filename: socket-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: socket.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 22:40:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.socket.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 00:01:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.socket.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 21:10:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: socket.dev\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"pki.goog;\
  \ cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - notion\n  - openai\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/socket/security/socket-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Security
- Software Supply Chain Security
- Dependency Scanning
- Software Composition Analysis
- Vulnerability Management
- Open Source Security
- DevSecOps
- SBOM
- Package Analysis
---
