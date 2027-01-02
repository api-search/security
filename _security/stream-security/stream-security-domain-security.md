---
api_specs:
- filename: stream-security-attack-paths-api-openapi.yml
  format: yaml
  label: Stream.Security Attack Paths API
  slug: stream-security-attack-paths-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stream-security/openapi/stream-security-attack-paths-api-openapi.yml
- filename: stream-security-canaries-api-openapi.yml
  format: yaml
  label: Stream.Security Canaries API
  slug: stream-security-canaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stream-security/openapi/stream-security-canaries-api-openapi.yml
- filename: stream-security-config-changes-api-openapi.yml
  format: yaml
  label: Stream.Security Config Changes API
  slug: stream-security-config-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stream-security/openapi/stream-security-config-changes-api-openapi.yml
- filename: stream-security-detection-rules-api-openapi.yml
  format: yaml
  label: Stream.Security Detection Rules API
  slug: stream-security-detection-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stream-security/openapi/stream-security-detection-rules-api-openapi.yml
- filename: stream-security-integrations-api-openapi.yml
  format: yaml
  label: Stream.Security Integrations API
  slug: stream-security-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stream-security/openapi/stream-security-integrations-api-openapi.yml
- filename: stream-security-inventory-api-openapi.yml
  format: yaml
  label: Stream.Security Inventory API
  slug: stream-security-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stream-security/openapi/stream-security-inventory-api-openapi.yml
- filename: stream-security-network-identity-logs-api-openapi.yml
  format: yaml
  label: Stream.Security Network & Identity Logs API
  slug: stream-security-network-identity-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stream-security/openapi/stream-security-network-identity-logs-api-openapi.yml
- filename: stream-security-notifications-api-openapi.yml
  format: yaml
  label: Stream.Security Notifications API
  slug: stream-security-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stream-security/openapi/stream-security-notifications-api-openapi.yml
- filename: stream-security-posture-security-api-openapi.yml
  format: yaml
  label: Stream.Security Posture Security API
  slug: stream-security-posture-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stream-security/openapi/stream-security-posture-security-api-openapi.yml
- filename: stream-security-threat-detection-api-openapi.yml
  format: yaml
  label: Stream.Security Threat Detection API
  slug: stream-security-threat-detection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stream-security/openapi/stream-security-threat-detection-api-openapi.yml
- filename: stream-security-vulnerabilities-api-openapi.yml
  format: yaml
  label: Stream.Security Vulnerabilities API
  slug: stream-security-vulnerabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stream-security/openapi/stream-security-vulnerabilities-api-openapi.yml
- filename: stream-security-workspaces-api-openapi.yml
  format: yaml
  label: Stream.Security Workspaces API
  slug: stream-security-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stream-security/openapi/stream-security-workspaces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: stream.security
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
  - slack
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: streamsec.io
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 25 11:09:51 2027 GMT
  host: www.stream.security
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
- cert_expires: Mar 12 08:32:58 2027 GMT
  host: docs.streamsec.io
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
- cert_expires: Feb 21 23:59:59 2027 GMT
  host: app.streamsec.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Stream.Security Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stream.Security, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Stream.Security
provider_slug: stream-security
slug: stream-security-domain-security
source_filename: stream-security-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.stream.security\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 11:09:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.streamsec.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 08:32:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.streamsec.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: stream.security\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  - slack\n\
  \  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: streamsec.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stream-security/security/stream-security-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Security
- Cloud Security
- Cloud Detection and Response
- CNAPP
- Threat Detection
- Vulnerability Management
- Kubernetes
- Observability
- DevSecOps
- Artificial Intelligence
---
