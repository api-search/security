---
api_specs:
- filename: blixtworks-com-api-openapi.json
  format: json
  label: img-categorize Api API
  slug: img-categorize-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blixtworks-com/openapi/_original/blixtworks-com-api-openapi.json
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
  domain: blixtworks.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 24 19:17:39 2027 GMT
  host: blixtworks.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 20:54:29 2027 GMT
  host: www.blixtworks.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Blixtworks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blixtworks, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Blixtworks
provider_slug: blixtworks-com
slug: blixtworks-com-domain-security
source_filename: blixtworks-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blixtworks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 19:17:39 2027 GMT\n  hsts: false\n- host: www.blixtworks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 20:54:29 2027 GMT\n  hsts: false\ndomains:\n- domain: blixtworks.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blixtworks-com/security/blixtworks-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Vision
- OCR
- Embeddings
---
