---
api_specs:
- filename: scalelist-com-agent-api-openapi.yml
  format: yaml
  label: Scalelist Agent API
  slug: scalelist-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scalelist-com/openapi/scalelist-com-agent-api-openapi.yml
- filename: scalelist-com-zeroclick-api-openapi.yml
  format: yaml
  label: Scalelist Zeroclick API
  slug: scalelist-com-zeroclick-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scalelist-com/openapi/scalelist-com-zeroclick-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: scalelist.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 24 10:39:44 2027 GMT
  host: scalelist.com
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
- cert_expires: Feb  4 10:28:29 2027 GMT
  host: agents.scalelist.com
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
name: Scalelist Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Scalelist, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Scalelist
provider_slug: scalelist-com
slug: scalelist-com-domain-security
source_filename: scalelist-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scalelist.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 10:39:44 2027 GMT\n  hsts: false\n- host: agents.scalelist.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 10:28:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: scalelist.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scalelist-com/security/scalelist-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Lead Generation
- Artificial Intelligence
- B2B Data
- Email Verification
- Software-as-a-Service
---
