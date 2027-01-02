---
api_specs:
- filename: hypernatt-com-api-openapi.json
  format: json
  label: HYPERNATT API Gateway API
  slug: hypernatt-api-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypernatt-com/openapi/_original/hypernatt-com-api-openapi.json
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
  domain: hypernatt.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
hosts:
- cert_expires: Jan 27 14:02:33 2027 GMT
  host: hypernatt.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 14:02:33 2027 GMT
  host: api.hypernatt.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: HyperNatt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HyperNatt, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: HyperNatt
provider_slug: hypernatt-com
slug: hypernatt-com-domain-security
source_filename: hypernatt-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hypernatt.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 14:02:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.hypernatt.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 14:02:33 2027 GMT\n  hsts: null\ndomains:\n- domain: hypernatt.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hypernatt-com/security/hypernatt-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Cryptocurrency
- Trading
- Data
- Agent Tools
- Company
---
