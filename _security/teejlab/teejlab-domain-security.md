---
api_specs:
- filename: teejlab-openapi-generated.yml
  format: yaml
  label: TeejLab API
  slug: teejlab-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teejlab/openapi/_ae-authored/teejlab-openapi-generated.yml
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
  domain: teejlab.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 30 23:59:59 2027 GMT
  host: teejlab.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jun 24 00:10:14 2027 GMT
  host: apidiscovery.teejlab.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: TeejLab Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TeejLab, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: TeejLab
provider_slug: teejlab
slug: teejlab-domain-security
source_filename: teejlab-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: teejlab.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 30 23:59:59 2027 GMT\n  hsts: false\n- host: apidiscovery.teejlab.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 24 00:10:14 2027 GMT\n  hsts: false\ndomains:\n- domain: teejlab.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/teejlab/security/teejlab-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- API Discovery
- API Security
- API Governance
- API Marketplace
- API Monetization
- DevSecOps
- Compliance
---
