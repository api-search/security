---
api_specs:
- filename: markifact-com-connections-api-openapi.yml
  format: yaml
  label: markifact-com Connections API
  slug: markifact-com-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/markifact-com/openapi/markifact-com-connections-api-openapi.yml
- filename: markifact-com-credits-api-openapi.yml
  format: yaml
  label: markifact-com Credits API
  slug: markifact-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/markifact-com/openapi/markifact-com-credits-api-openapi.yml
- filename: markifact-com-logs-api-openapi.yml
  format: yaml
  label: markifact-com Logs API
  slug: markifact-com-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/markifact-com/openapi/markifact-com-logs-api-openapi.yml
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
  domain: markifact.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Jan 24 22:51:39 2027 GMT
  host: www.markifact.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 10:26:49 2027 GMT
  host: docs.markifact.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 14:26:55 2027 GMT
  host: api.markifact.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: markifact-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for markifact-com, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: markifact-com
provider_slug: markifact-com
slug: markifact-com-domain-security
source_filename: markifact-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.markifact.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 22:51:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.markifact.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 10:26:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.markifact.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 14:26:55 2027 GMT\n  hsts: null\ndomains:\n- domain: markifact.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/markifact-com/security/markifact-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Marketing Automation
- Ad Management
- Reporting
- Workflow Automation
- Marketing Operations
- Data Integration
---
