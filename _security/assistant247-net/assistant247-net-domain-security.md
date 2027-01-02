---
api_specs:
- filename: assistant247-net-appliances-api-openapi.yml
  format: yaml
  label: AssistAnt 24/7 Appliances API
  slug: assistant247-net-appliances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assistant247-net/openapi/assistant247-net-appliances-api-openapi.yml
- filename: assistant247-net-assistant-pro-directory-api-openapi.yml
  format: yaml
  label: AssistAnt 24/7 AssistAnt Pro Directory API
  slug: assistant247-net-assistant-pro-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assistant247-net/openapi/assistant247-net-assistant-pro-directory-api-openapi.yml
- filename: assistant247-net-pros-api-openapi.yml
  format: yaml
  label: AssistAnt 24/7 Pros API
  slug: assistant247-net-pros-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assistant247-net/openapi/assistant247-net-pros-api-openapi.yml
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
  domain: assistant247.net
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 00:02:47 2027 GMT
  host: assistant247.net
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AssistAnt 24/7 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AssistAnt 24/7, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: AssistAnt 24/7
provider_slug: assistant247-net
slug: assistant247-net-domain-security
source_filename: assistant247-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: assistant247.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 00:02:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: assistant247.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/assistant247-net/security/assistant247-net-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Marketplace
- Local Services
- Home Repair
- Freelancers
- Small Business
---
