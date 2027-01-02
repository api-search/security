---
api_specs:
- filename: foliyo-io-openapi-generated.yml
  format: yaml
  label: Foliyo API
  slug: foliyo-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foliyo-io/openapi/_ae-authored/foliyo-io-openapi-generated.yml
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
  domain: foliyo.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 09:30:48 2027 GMT
  host: foliyo.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 08:11:09 2027 GMT
  host: docs.foliyo.io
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
name: Foliyo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Foliyo, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Foliyo
provider_slug: foliyo-io
slug: foliyo-io-domain-security
source_filename: foliyo-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: foliyo.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 09:30:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.foliyo.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 08:11:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: foliyo.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/foliyo-io/security/foliyo-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Reports
- Proposals
- Branding
- Software-as-a-Service
---
