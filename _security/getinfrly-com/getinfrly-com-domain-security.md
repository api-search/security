---
api_specs:
- filename: getinfrly-com-openapi-generated.yml
  format: yaml
  label: Infrly API
  slug: getinfrly-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getinfrly-com/openapi/_ae-authored/getinfrly-com-openapi-generated.yml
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
  domain: getinfrly.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 11:34:34 2027 GMT
  host: getinfrly.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 16:38:41 2027 GMT
  host: docs.getinfrly.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 09:14:34 2027 GMT
  host: mcp.getinfrly.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Infrly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Infrly, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Infrly
provider_slug: getinfrly-com
slug: getinfrly-com-domain-security
source_filename: getinfrly-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getinfrly.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 11:34:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.getinfrly.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 16:38:41 2027 GMT\n  hsts: false\n- host: mcp.getinfrly.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 09:14:34 2027 GMT\n  hsts: null\ndomains:\n- domain: getinfrly.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getinfrly-com/security/getinfrly-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Platform-as-a-Service
- Deployment
- Web App
- Static Sites
- PostgreSQL
- Open Source
---
