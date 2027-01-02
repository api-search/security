---
api_specs:
- filename: jobflow-openapi.json
  format: json
  label: Jobflow API
  slug: jobflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kulalabs-ch/openapi/_original/jobflow-openapi.json
- filename: pazair-openapi.json
  format: json
  label: PazAIr API
  slug: pazair-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kulalabs-ch/openapi/_original/pazair-openapi.json
- filename: agents-openapi.json
  format: json
  label: Agents API
  slug: agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kulalabs-ch/openapi/_original/agents-openapi.json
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
  domain: kulalabs.ch
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 19:44:55 2027 GMT
  host: kulalabs.ch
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
- cert_expires: Feb 16 11:45:37 2027 GMT
  host: jobflow.kulalabs.ch
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Mar  2 19:44:55 2027 GMT
  host: pazair.kulalabs.ch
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: kulalabs-ch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for kulalabs-ch, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: kulalabs-ch
provider_slug: kulalabs-ch
slug: kulalabs-ch-domain-security
source_filename: kulalabs-ch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kulalabs.ch\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 19:44:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: jobflow.kulalabs.ch\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 11:45:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: pazair.kulalabs.ch\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 19:44:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: kulalabs.ch\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf:\
  \ true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kulalabs-ch/security/kulalabs-ch-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Software
- Artificial Intelligence
- Water
- Switzerland
- Automation
---
