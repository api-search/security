---
api_specs:
- filename: splunk-data-inputs-api-openapi.yml
  format: yaml
  label: Splunk Data Inputs API
  slug: splunk-data-inputs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splunk/openapi/splunk-data-inputs-api-openapi.yml
- filename: splunk-index-api-openapi.yml
  format: yaml
  label: Splunk Index API
  slug: splunk-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splunk/openapi/splunk-index-api-openapi.yml
- filename: splunk-search-api-openapi.yml
  format: yaml
  label: Splunk Search API
  slug: splunk-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splunk/openapi/splunk-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: splunk.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
  - miro
  - notion
  - postman
  - stripe
hosts:
- cert_expires: Jun 30 23:59:59 2027 GMT
  host: www.splunk.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 02:47:23 2027 GMT
  host: help.splunk.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 14 21:42:04 2027 GMT
  host: docs.splunk.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Splunk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Splunk, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Splunk
provider_slug: splunk
slug: splunk-domain-security
source_filename: splunk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.splunk.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 30 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: help.splunk.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 02:47:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.splunk.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 21:42:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: splunk.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - notion\n  - postman\n  - stripe\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/splunk/security/splunk-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Analytics
- Data Analysis
- Logging
- Machine Data
- Monitoring
- Observability
- Platform
- Security
- SIEM
---
