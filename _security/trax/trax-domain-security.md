---
api_specs:
- filename: trax-openapi-generated.yml
  format: yaml
  label: Trax API
  slug: trax-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trax/openapi/_ae-authored/trax-openapi-generated.yml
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
  domain: traxretail.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - globalsign
  - microsoft
hosts:
- cert_expires: Jan 28 07:31:43 2027 GMT
  host: traxretail.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 18:52:20 2027 GMT
  host: www.apidoc.traxretail.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 14 13:39:13 2027 GMT
  host: services.traxretail.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Trax Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trax, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Trax
provider_slug: trax
slug: trax-domain-security
source_filename: trax-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: traxretail.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 07:31:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.apidoc.traxretail.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 18:52:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: services.traxretail.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 14 13:39:13 2027 GMT\n  hsts: false\ndomains:\n- domain: traxretail.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - globalsign\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trax/security/trax-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Enterprise
- Retail
- Computer Vision
- Image Recognition
- Consumer Packaged Goods
- Retail Execution
- Merchandising
- Software-as-a-Service
- Retail Management
- In-store Analytics
- Shelf Execution
- Pricing Compliance
- Field Team Productivity
---
