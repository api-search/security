---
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
  domain: banyaninfrastructure.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Jan 26 12:21:50 2027 GMT
  host: banyaninfrastructure.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Banyaninfrastructurecorporation Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Banyaninfrastructurecorporation, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Banyaninfrastructurecorporation
provider_slug: banyaninfrastructurecorporation
slug: banyaninfrastructurecorporation-domain-security
source_filename: banyaninfrastructurecorporation-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: banyaninfrastructure.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 12:21:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: banyaninfrastructure.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/banyaninfrastructurecorporation/security/banyaninfrastructurecorporation-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Infrastructure
- Renewable Energy
- Software-as-a-Service
- Project Management
- Company
---
