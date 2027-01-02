---
api_specs:
- filename: sw-cpas-com-openapi.json
  format: json
  label: SW Accounting Public API
  slug: sw-accounting-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sw-cpas-com/openapi/sw-cpas-com-openapi.json
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-31'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sw-cpas.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar 10 06:03:08 2027 GMT
  host: sw-cpas.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SW ACCOUNTING & CONSULTING CORP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SW ACCOUNTING & CONSULTING CORP, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SW ACCOUNTING & CONSULTING CORP
provider_slug: sw-cpas-com
slug: sw-cpas-com-domain-security
source_filename: sw-cpas-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-31'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sw-cpas.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 06:03:08 2027 GMT\n  hsts: false\ndomains:\n- domain: sw-cpas.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-31'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sw-cpas-com/security/sw-cpas-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Accounting
- Tax
- Advisory
- Dental
- Restaurant
- ESG
- Cross-Border
- CPA
---
