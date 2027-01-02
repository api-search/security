---
api_specs:
- filename: eraser-ai-requests-api-openapi.yml
  format: yaml
  label: Eraser AI Requests API
  slug: eraser-ai-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eraser/openapi/eraser-ai-requests-api-openapi.yml
- filename: eraser-audit-logs-api-openapi.yml
  format: yaml
  label: Eraser Audit Logs API
  slug: eraser-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eraser/openapi/eraser-audit-logs-api-openapi.yml
- filename: eraser-diagram-elements-api-openapi.yml
  format: yaml
  label: Eraser Diagram Elements API
  slug: eraser-diagram-elements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eraser/openapi/eraser-diagram-elements-api-openapi.yml
- filename: eraser-diagrams-ai-api-openapi.yml
  format: yaml
  label: Eraser Diagrams (AI) API
  slug: eraser-diagrams-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eraser/openapi/eraser-diagrams-ai-api-openapi.yml
- filename: eraser-files-api-openapi.yml
  format: yaml
  label: Eraser Files API
  slug: eraser-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eraser/openapi/eraser-files-api-openapi.yml
- filename: eraser-folders-api-openapi.yml
  format: yaml
  label: Eraser Folders API
  slug: eraser-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eraser/openapi/eraser-folders-api-openapi.yml
- filename: eraser-usage-metrics-api-openapi.yml
  format: yaml
  label: Eraser Usage Metrics API
  slug: eraser-usage-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eraser/openapi/eraser-usage-metrics-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: eraser.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
  - notion
  - openai
hosts:
- cert_expires: Feb 28 02:31:37 2027 GMT
  host: www.eraser.io
  hsts: true
  hsts_max_age: 2592000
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
- cert_expires: Mar  1 02:12:40 2027 GMT
  host: docs.eraser.io
  hsts: true
  hsts_max_age: 2592000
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
- cert_expires: Jan  5 05:06:21 2027 GMT
  host: app.eraser.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Eraser Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Eraser, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Eraser
provider_slug: eraser
slug: eraser-domain-security
source_filename: eraser-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.eraser.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 02:31:37 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: docs.eraser.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 02:12:40 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: app.eraser.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 05:06:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: eraser.io\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue\
  \ \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  - notion\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/eraser/security/eraser-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Diagramming
- Documentation
- Artificial Intelligence
- Technical Documentation
- Architecture
- Developer Tools
---
