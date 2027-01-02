---
api_specs:
- filename: tradingagentapp-com-bulk-api-openapi.yml
  format: yaml
  label: Trading Agent Data Bulk API
  slug: tradingagentapp-com-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingagentapp-com/openapi/tradingagentapp-com-bulk-api-openapi.yml
- filename: tradingagentapp-com-fundamentals-api-openapi.yml
  format: yaml
  label: Trading Agent Data Fundamentals API
  slug: tradingagentapp-com-fundamentals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingagentapp-com/openapi/tradingagentapp-com-fundamentals-api-openapi.yml
- filename: tradingagentapp-com-reference-api-openapi.yml
  format: yaml
  label: Trading Agent Data Reference API
  slug: tradingagentapp-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingagentapp-com/openapi/tradingagentapp-com-reference-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-27'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tradingagentapp.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 22:02:55 2027 GMT
  host: www.tradingagentapp.com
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
name: Trading Agent Data Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trading Agent Data, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Trading Agent Data
provider_slug: tradingagentapp-com
slug: tradingagentapp-com-domain-security
source_filename: tradingagentapp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tradingagentapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 22:02:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: tradingagentapp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tradingagentapp-com/security/tradingagentapp-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Financial Data
- API
- Data Licensing
- Market Research
---
