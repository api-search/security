---
api_specs:
- filename: rubrik-client-token-api-openapi.yml
  format: yaml
  label: Rubrik Client Token API
  slug: rubrik-client-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rubrik/openapi/rubrik-client-token-api-openapi.yml
- filename: rubrik-session-api-openapi.yml
  format: yaml
  label: Rubrik Session API
  slug: rubrik-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rubrik/openapi/rubrik-session-api-openapi.yml
- filename: rubrik-oauth-api-openapi.yml
  format: yaml
  label: Rubrik OAUTH API
  slug: rubrik-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rubrik/openapi/rubrik-oauth-api-openapi.yml
- filename: rubrik-graph-ql-api-openapi.yml
  format: yaml
  label: Rubrik Graph QL API
  slug: rubrik-graph-ql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rubrik/openapi/rubrik-graph-ql-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rubrik.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - facebook
  - google
  - notion
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: terraform.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan  5 23:59:59 2027 GMT
  host: www.rubrik.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 19 01:14:18 2027 GMT
  host: developer.rubrik.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  6 23:59:59 2027 GMT
  host: registry.terraform.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Rubrik Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rubrik, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Rubrik
provider_slug: rubrik
slug: rubrik-domain-security
source_filename: rubrik-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rubrik.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 23:59:59 2027 GMT\n  hsts: null\n- host: developer.rubrik.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 01:14:18 2027 GMT\n  hsts: false\n- host: registry.terraform.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: rubrik.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - notion\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: terraform.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rubrik/security/rubrik-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Backup
- Cyber Recovery
- Data Security
- Data Security Posture Management
- GraphQL
- Ransomware Recovery
- REST API
- SaaS Protection
- Threat Analytics
- Zero Trust
---
