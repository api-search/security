---
api_specs:
- filename: the-promenade-payments-api-openapi.yml
  format: yaml
  label: The Promenade Payments API
  slug: the-promenade-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-promenade/openapi/the-promenade-payments-api-openapi.yml
- filename: the-promenade-session-api-openapi.yml
  format: yaml
  label: The Promenade Session API
  slug: the-promenade-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-promenade/openapi/the-promenade-session-api-openapi.yml
- filename: the-promenade-signup-api-openapi.yml
  format: yaml
  label: The Promenade Signup API
  slug: the-promenade-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-promenade/openapi/the-promenade-signup-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: simcluster.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 20:57:39 2027 GMT
  host: simcluster.ai
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: The Promenade Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Promenade, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: The Promenade
provider_slug: the-promenade
slug: the-promenade-domain-security
source_filename: the-promenade-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: simcluster.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 20:57:39 2027 GMT\n  hsts: false\ndomains:\n- domain: simcluster.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/the-promenade/security/the-promenade-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Agents
- MCP
- Media Generation
- Social Network
- Generative AI
- Gaming
---
