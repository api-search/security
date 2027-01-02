---
api_specs:
- filename: voidpet-discovery-api-openapi.yml
  format: yaml
  label: Voidpet Discovery API
  slug: voidpet-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voidpet/openapi/voidpet-discovery-api-openapi.yml
- filename: voidpet-health-api-openapi.yml
  format: yaml
  label: Voidpet Health API
  slug: voidpet-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voidpet/openapi/voidpet-health-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      - h3
      target: voidpet.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: voidpet.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 10 04:37:14 2027 GMT
  host: www.voidpet.com
  hsts: false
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
- cert_expires: Feb 16 04:22:20 2027 GMT
  host: voidpet.com
  hsts: false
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
name: Voidpet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Voidpet, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Voidpet
provider_slug: voidpet
slug: voidpet-domain-security
source_filename: voidpet-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.voidpet.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 04:37:14 2027 GMT\n  hsts: false\n- host: voidpet.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 04:22:20 2027 GMT\n  hsts: false\ndomains:\n- domain: voidpet.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: voidpet.com\n      alpn:\n      - h2\n      - h3\n   \
  \ agents: []\n"
source_yaml_url: https://artifacts.apis.io/voidpet/security/voidpet-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Games
- Gaming
- Mental Health
- Wellness
- Discovery
- Agents
- MCP
- Read Only
---
