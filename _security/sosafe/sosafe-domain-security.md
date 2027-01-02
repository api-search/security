---
api_specs:
- filename: sosafe-analytics-api-openapi.yml
  format: yaml
  label: SoSafe Analytics API
  slug: sosafe-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sosafe/openapi/sosafe-analytics-api-openapi.yml
- filename: sosafe-authentication-api-openapi.yml
  format: yaml
  label: SoSafe Authentication API
  slug: sosafe-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sosafe/openapi/sosafe-authentication-api-openapi.yml
- filename: sosafe-elearning-campaigns-api-openapi.yml
  format: yaml
  label: SoSafe eLearning Campaigns API
  slug: sosafe-elearning-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sosafe/openapi/sosafe-elearning-campaigns-api-openapi.yml
- filename: sosafe-learning-api-openapi.yml
  format: yaml
  label: SoSafe Learning API
  slug: sosafe-learning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sosafe/openapi/sosafe-learning-api-openapi.yml
- filename: sosafe-phishing-simulation-api-openapi.yml
  format: yaml
  label: SoSafe Phishing simulation API
  slug: sosafe-phishing-simulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sosafe/openapi/sosafe-phishing-simulation-api-openapi.yml
- filename: sosafe-users-api-openapi.yml
  format: yaml
  label: SoSafe Users API
  slug: sosafe-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sosafe/openapi/sosafe-users-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sosafe-awareness.com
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
  - facebook
  - google
  - miro
hosts:
- cert_expires: Feb 17 16:59:43 2027 GMT
  host: sosafe-awareness.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SoSafe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SoSafe, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SoSafe
provider_slug: sosafe
slug: sosafe-domain-security
source_filename: sosafe-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sosafe-awareness.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 16:59:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sosafe-awareness.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sosafe/security/sosafe-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cybersecurity
- Security Awareness
- Human Risk Management
- Phishing Simulation
- E-Learning
- Germany
---
