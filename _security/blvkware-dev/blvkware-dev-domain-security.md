---
api_specs:
- filename: blvkware-dev-check-api-openapi.yml
  format: yaml
  label: BlvkWare Check API
  slug: blvkware-dev-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blvkware-dev/openapi/blvkware-dev-check-api-openapi.yml
- filename: blvkware-dev-corpus-api-openapi.yml
  format: yaml
  label: BlvkWare Corpus API
  slug: blvkware-dev-corpus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blvkware-dev/openapi/blvkware-dev-corpus-api-openapi.yml
- filename: blvkware-dev-meta-api-openapi.yml
  format: yaml
  label: BlvkWare Meta API
  slug: blvkware-dev-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blvkware-dev/openapi/blvkware-dev-meta-api-openapi.yml
- filename: blvkware-dev-watch-api-openapi.yml
  format: yaml
  label: BlvkWare Watch API
  slug: blvkware-dev-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blvkware-dev/openapi/blvkware-dev-watch-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: blvkware.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 01:28:10 2027 GMT
  host: blvkware.dev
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
- cert_expires: Feb 10 02:43:41 2027 GMT
  host: api.blvkware.dev
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: BlvkWare Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BlvkWare, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: BlvkWare
provider_slug: blvkware-dev
slug: blvkware-dev-domain-security
source_filename: blvkware-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blvkware.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 01:28:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.blvkware.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 02:43:41 2027 GMT\n  hsts: null\ndomains:\n- domain: blvkware.dev\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blvkware-dev/security/blvkware-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Agents
- Kit
- Automation
- Marketplace
- Company
---
