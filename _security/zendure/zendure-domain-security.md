---
api_specs:
- filename: zendure-properties-api-openapi.yml
  format: yaml
  label: Zendure Properties API
  slug: zendure-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zendure/openapi/zendure-properties-api-openapi.yml
- filename: zendure-rpc-api-openapi.yml
  format: yaml
  label: Zendure Rpc API
  slug: zendure-rpc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zendure/openapi/zendure-rpc-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zendure.com
  mta_sts: false
  mx: 8
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 25 15:06:26 2027 GMT
  host: zendure.com
  hsts: true
  hsts_max_age: 7889238
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Zendure Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zendure, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Zendure
provider_slug: zendure
slug: zendure-domain-security
source_filename: zendure-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zendure.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 15:06:26 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\ndomains:\n- domain: zendure.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx: 8\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zendure/security/zendure-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Energy
- Hardware
- Portable Power
- Solar
- Sustainability
---
