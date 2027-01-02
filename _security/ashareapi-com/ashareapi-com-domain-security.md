---
api_specs:
- filename: ashareapi-com-free-api-openapi.yml
  format: yaml
  label: ashareapi-com Free API
  slug: ashareapi-com-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ashareapi-com/openapi/ashareapi-com-free-api-openapi.yml
- filename: ashareapi-com-market-kline-api-openapi.yml
  format: yaml
  label: ashareapi-com Market Kline API
  slug: ashareapi-com-market-kline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ashareapi-com/openapi/ashareapi-com-market-kline-api-openapi.yml
- filename: ashareapi-com-pro-api-openapi.yml
  format: yaml
  label: ashareapi-com Pro API
  slug: ashareapi-com-pro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ashareapi-com/openapi/ashareapi-com-pro-api-openapi.yml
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
  domain: ashareapi.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 23 15:01:32 2027 GMT
  host: ashareapi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 11:57:30 2027 GMT
  host: api.ashareapi.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ashareapi-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ashareapi-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ashareapi-com
provider_slug: ashareapi-com
slug: ashareapi-com-domain-security
source_filename: ashareapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ashareapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 15:01:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.ashareapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 11:57:30 2027 GMT\n  hsts: false\ndomains:\n- domain: ashareapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ashareapi-com/security/ashareapi-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Finance
- Stock Market
- Data API
- China
---
