---
api_specs:
- filename: parseur-async-api-openapi.yml
  format: yaml
  label: Parseur Async API
  slug: parseur-async-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseur/openapi/parseur-async-api-openapi.yml
- filename: parseur-bootstrap-api-openapi.yml
  format: yaml
  label: Parseur Bootstrap API
  slug: parseur-bootstrap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseur/openapi/parseur-bootstrap-api-openapi.yml
- filename: parseur-document-api-openapi.yml
  format: yaml
  label: Parseur Document API
  slug: parseur-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseur/openapi/parseur-document-api-openapi.yml
- filename: parseur-parser-api-openapi.yml
  format: yaml
  label: Parseur Parser API
  slug: parseur-parser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseur/openapi/parseur-parser-api-openapi.yml
- filename: parseur-template-api-openapi.yml
  format: yaml
  label: Parseur Template API
  slug: parseur-template-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseur/openapi/parseur-template-api-openapi.yml
- filename: parseur-webhook-api-openapi.yml
  format: yaml
  label: Parseur Webhook API
  slug: parseur-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseur/openapi/parseur-webhook-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - mcp
      - h2
      target: api.parseur.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: parseur.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - openai
hosts:
- cert_expires: Feb  9 12:26:12 2027 GMT
  host: parseur.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 10 11:29:46 2027 GMT
  host: app.parseur.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan  9 00:04:58 2027 GMT
  host: developer.parseur.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Parseur Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Parseur, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Parseur
provider_slug: parseur
slug: parseur-domain-security
source_filename: parseur-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: parseur.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 12:26:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.parseur.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 11:29:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.parseur.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  9 00:04:58 2027 GMT\n  hsts: false\ndomains:\n- domain: parseur.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - openai\n  mx: 6\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: api.parseur.com\n      alpn:\n      - mcp\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/parseur/security/parseur-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Document Parsing
- Document Processing
- Document Extraction
- Email Parsing
- OCR
- Data Extraction
- Vision AI
- Automation
- Webhook
- Mailboxes
- Software-as-a-Service
---
