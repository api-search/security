---
api_specs:
- filename: the-forecasting-company-api-reference-api-openapi.yml
  format: yaml
  label: The Forecasting Company API Reference API
  slug: the-forecasting-company-api-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-forecasting-company/openapi/the-forecasting-company-api-reference-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: theforecastingcompany.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Mar 13 03:11:28 2027 GMT
  host: www.theforecastingcompany.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: The Forecasting Company Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Forecasting Company, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: The Forecasting Company
provider_slug: the-forecasting-company
slug: the-forecasting-company-domain-security
source_filename: the-forecasting-company-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.theforecastingcompany.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 03:11:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: theforecastingcompany.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/the-forecasting-company/security/the-forecasting-company-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Forecasting
- Time Series
- Machine Learning
- Foundation Models
- Artificial Intelligence
- MCP
---
