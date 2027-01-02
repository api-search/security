---
api_specs:
- filename: gopathwize-com-openapi-generated.yml
  format: yaml
  label: Pathwize API
  slug: gopathwize-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gopathwize-com/openapi/_ae-authored/gopathwize-com-openapi-generated.yml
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
  domain: gopathwize.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 10:40:37 2027 GMT
  host: gopathwize.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 14:23:52 2027 GMT
  host: www.gopathwize.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Pathwize Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pathwize, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Pathwize
provider_slug: gopathwize-com
slug: gopathwize-com-domain-security
source_filename: gopathwize-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gopathwize.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 10:40:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.gopathwize.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 14:23:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: gopathwize.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gopathwize-com/security/gopathwize-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Data Provenance
- EU Compliance
- Expert Network
- Pathwize
---
