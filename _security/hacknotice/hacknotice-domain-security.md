---
api_specs:
- filename: hacknotice-alerts-api-openapi.yml
  format: yaml
  label: HackNotice Alerts API
  slug: hacknotice-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hacknotice/openapi/hacknotice-alerts-api-openapi.yml
- filename: hacknotice-all-business-accounts-api-openapi.yml
  format: yaml
  label: HackNotice All Business Accounts API
  slug: hacknotice-all-business-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hacknotice/openapi/hacknotice-all-business-accounts-api-openapi.yml
- filename: hacknotice-calc-endpoints-api-openapi.yml
  format: yaml
  label: HackNotice Calc endpoints API
  slug: hacknotice-calc-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hacknotice/openapi/hacknotice-calc-endpoints-api-openapi.yml
- filename: hacknotice-deprecated-api-openapi.yml
  format: yaml
  label: HackNotice Deprecated API
  slug: hacknotice-deprecated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hacknotice/openapi/hacknotice-deprecated-api-openapi.yml
- filename: hacknotice-domain-business-accounts-api-openapi.yml
  format: yaml
  label: HackNotice Domain Business Accounts API
  slug: hacknotice-domain-business-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hacknotice/openapi/hacknotice-domain-business-accounts-api-openapi.yml
- filename: hacknotice-enduser-business-accounts-api-openapi.yml
  format: yaml
  label: HackNotice Enduser Business Accounts API
  slug: hacknotice-enduser-business-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hacknotice/openapi/hacknotice-enduser-business-accounts-api-openapi.yml
- filename: hacknotice-research-service-accounts-api-openapi.yml
  format: yaml
  label: HackNotice Research Service Accounts API
  slug: hacknotice-research-service-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hacknotice/openapi/hacknotice-research-service-accounts-api-openapi.yml
- filename: hacknotice-third-party-accounts-api-openapi.yml
  format: yaml
  label: HackNotice Third Party Accounts API
  slug: hacknotice-third-party-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hacknotice/openapi/hacknotice-third-party-accounts-api-openapi.yml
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
  domain: hacknotice.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb  8 04:25:41 2027 GMT
  host: hacknotice.com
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
- host: mcp.hacknotice.com
  https: false
  https_record:
    present: false
- cert_expires: Feb  8 04:25:41 2027 GMT
  host: api-docs.hacknotice.com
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
name: HackNotice Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HackNotice, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: HackNotice
provider_slug: hacknotice
slug: hacknotice-domain-security
source_filename: hacknotice-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hacknotice.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 04:25:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.hacknotice.com\n  https_record:\n    present: false\n  https: false\n- host: api-docs.hacknotice.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 04:25:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: hacknotice.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hacknotice/security/hacknotice-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Security
- Threat Intelligence
- Cybersecurity
- Dark Web Monitoring
- Data Breaches
- Credential Monitoring
- Third-Party Risk Management
- Vulnerability Management
- Ransomware
- Security Assessments
- Alerts
- Monitoring
---
