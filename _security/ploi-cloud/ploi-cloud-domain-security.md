---
api_specs:
- filename: ploi-cloud-openapi-generated.yml
  format: yaml
  label: Ploi Cloud API
  slug: ploi-cloud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ploi-cloud/openapi/_ae-authored/ploi-cloud-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: ploi.cloud
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Feb  8 07:04:57 2027 GMT
  host: ploi.cloud
  hsts: true
  hsts_max_age: 31536000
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
- host: api.ploi.cloud
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Ploi Cloud Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ploi Cloud, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Ploi Cloud
provider_slug: ploi-cloud
slug: ploi-cloud-domain-security
source_filename: ploi-cloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ploi.cloud\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 07:04:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.ploi.cloud\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: ploi.cloud\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ploi-cloud/security/ploi-cloud-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Cloud
- Hosting
- GDPR
- European
- Developers
---
