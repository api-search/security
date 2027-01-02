---
api_specs:
- filename: opensolar-openapi-generated.yml
  format: yaml
  label: Opensolar API
  slug: opensolar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensolar/openapi/_ae-authored/opensolar-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: opensolar.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
hosts:
- cert_expires: Jan 20 01:24:10 2027 GMT
  host: www.opensolar.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Opensolar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Opensolar, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Opensolar
provider_slug: opensolar
slug: opensolar-domain-security
source_filename: opensolar-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.opensolar.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 01:24:10 2027 GMT\n  hsts: false\ndomains:\n- domain: opensolar.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opensolar/security/opensolar-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Solar Design
- Project Management
- Finance Integration
- Marketplace
- Supplier Services
- CRM
---
