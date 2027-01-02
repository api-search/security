---
api_specs:
- filename: formslist-com-openapi.yml
  format: yaml
  label: FormsList API
  slug: formslist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formslist-com/openapi/formslist-com-openapi.yml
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
  domain: formslist.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 20:03:25 2027 GMT
  host: formslist.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: FormsList Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FormsList, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: FormsList
provider_slug: formslist-com
slug: formslist-com-domain-security
source_filename: formslist-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: formslist.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 20:03:25 2027 GMT\n  hsts: false\ndomains:\n- domain: formslist.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/formslist-com/security/formslist-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Form Backend
- Developer Tools
- Spam Protection
- Integration
- Software-as-a-Service
---
