---
api_specs:
- filename: foxnose-net-flux-openapi-generated.yml
  format: yaml
  label: foxnose-net flux API
  slug: flux-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foxnose-net/openapi/_ae-authored/foxnose-net-flux-openapi-generated.yml
- filename: foxnose-net-management-openapi-generated.yml
  format: yaml
  label: foxnose-net management API
  slug: management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foxnose-net/openapi/_ae-authored/foxnose-net-management-openapi-generated.yml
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
  domain: foxnose.net
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 16 11:48:54 2027 GMT
  host: foxnose.net
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 11:41:25 2027 GMT
  host: api.foxnose.net
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: foxnose-net Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for foxnose-net, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: foxnose-net
provider_slug: foxnose-net
slug: foxnose-net-domain-security
source_filename: foxnose-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: foxnose.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 11:48:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.foxnose.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 11:41:25 2027 GMT\n  hsts: false\ndomains:\n- domain: foxnose.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/foxnose-net/security/foxnose-net-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Networking
- Security
- Integration
---
