---
api_specs:
- filename: swimlane-applications-api-openapi.yml
  format: yaml
  label: Swimlane Applications API
  slug: swimlane-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swimlane/openapi/swimlane-applications-api-openapi.yml
- filename: swimlane-authentication-api-openapi.yml
  format: yaml
  label: Swimlane Authentication API
  slug: swimlane-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swimlane/openapi/swimlane-authentication-api-openapi.yml
- filename: swimlane-groups-api-openapi.yml
  format: yaml
  label: Swimlane Groups API
  slug: swimlane-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swimlane/openapi/swimlane-groups-api-openapi.yml
- filename: swimlane-logging-api-openapi.yml
  format: yaml
  label: Swimlane Logging API
  slug: swimlane-logging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swimlane/openapi/swimlane-logging-api-openapi.yml
- filename: swimlane-records-api-openapi.yml
  format: yaml
  label: Swimlane Records API
  slug: swimlane-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swimlane/openapi/swimlane-records-api-openapi.yml
- filename: swimlane-reports-api-openapi.yml
  format: yaml
  label: Swimlane Reports API
  slug: swimlane-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swimlane/openapi/swimlane-reports-api-openapi.yml
- filename: swimlane-settings-api-openapi.yml
  format: yaml
  label: Swimlane Settings API
  slug: swimlane-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swimlane/openapi/swimlane-settings-api-openapi.yml
- filename: swimlane-tasks-api-openapi.yml
  format: yaml
  label: Swimlane Tasks API
  slug: swimlane-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swimlane/openapi/swimlane-tasks-api-openapi.yml
- filename: swimlane-users-api-openapi.yml
  format: yaml
  label: Swimlane Users API
  slug: swimlane-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swimlane/openapi/swimlane-users-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:security@swimlane.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: swimlane.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
  - miro
  - openai
  - slack
hosts:
- cert_expires: Mar  6 14:15:41 2027 GMT
  host: swimlane.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 10 00:05:45 2027 GMT
  host: docs.swimlane.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Swimlane Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Swimlane, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Swimlane
provider_slug: swimlane
slug: swimlane-domain-security
source_filename: swimlane-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: swimlane.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 14:15:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.swimlane.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 00:05:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: swimlane.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:security@swimlane.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n\
  \  - cisco\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/swimlane/security/swimlane-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- SOAR
- Security Orchestration
- Automation
- Incident Response
- Playbooks
- Case Management
- Security Operations
- AI Agents
---
