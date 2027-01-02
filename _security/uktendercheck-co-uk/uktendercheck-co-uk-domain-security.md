---
api_specs:
- filename: uktendercheck-co-uk-bearer-api-api-openapi.yml
  format: yaml
  label: UK Tender Check Bearer API
  slug: uktendercheck-co-uk-bearer-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uktendercheck-co-uk/openapi/uktendercheck-co-uk-bearer-api-api-openapi.yml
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
  domain: uktendercheck.co.uk
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 00:18:36 2027 GMT
  host: uktendercheck.co.uk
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: UK Tender Check Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UK Tender Check, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: UK Tender Check
provider_slug: uktendercheck-co-uk
slug: uktendercheck-co-uk-domain-security
source_filename: uktendercheck-co-uk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: uktendercheck.co.uk\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 00:18:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: uktendercheck.co.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/uktendercheck-co-uk/security/uktendercheck-co-uk-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Tender
- Procurement
- United Kingdom
- Software-as-a-Service
- Marketplace
---
