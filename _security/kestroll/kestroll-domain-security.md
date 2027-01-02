---
api_specs:
- filename: kestroll-openapi-generated.yml
  format: yaml
  label: Kestroll API
  slug: kestroll-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kestroll/openapi/_ae-authored/kestroll-openapi-generated.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kestroll.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 21:18:59 2027 GMT
  host: www.kestroll.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Kestroll Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kestroll, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Kestroll
provider_slug: kestroll
slug: kestroll-domain-security
source_filename: kestroll-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kestroll.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 21:18:59 2027 GMT\n  hsts: false\ndomains:\n- domain: kestroll.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kestroll/security/kestroll-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Video Editing
- Artificial Intelligence
- Motion Graphics
---
