---
api_specs:
- filename: paintcolorhq-com-colors-api-openapi.yml
  format: yaml
  label: Paint Color HQ Colors API
  slug: paintcolorhq-com-colors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paintcolorhq-com/openapi/paintcolorhq-com-colors-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: paintcolorhq.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 20 14:59:48 2027 GMT
  host: www.paintcolorhq.com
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
name: Paint Color HQ Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Paint Color HQ, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Paint Color HQ
provider_slug: paintcolorhq-com
slug: paintcolorhq-com-domain-security
source_filename: paintcolorhq-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.paintcolorhq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 20 14:59:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: paintcolorhq.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/paintcolorhq-com/security/paintcolorhq-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Paint Colors
- Color Matching
- Color Science
- Home Improvement
- Interior Design
- MCP
---
