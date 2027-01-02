---
api_specs:
- filename: adaptive-security-audit-logs-api-openapi.yml
  format: yaml
  label: Adaptive Security Audit Logs API
  slug: adaptive-security-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptive-security/openapi/adaptive-security-audit-logs-api-openapi.yml
- filename: adaptive-security-groups-api-openapi.yml
  format: yaml
  label: Adaptive Security Groups API
  slug: adaptive-security-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptive-security/openapi/adaptive-security-groups-api-openapi.yml
- filename: adaptive-security-phishing-api-openapi.yml
  format: yaml
  label: Adaptive Security Phishing API
  slug: adaptive-security-phishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptive-security/openapi/adaptive-security-phishing-api-openapi.yml
- filename: adaptive-security-training-api-openapi.yml
  format: yaml
  label: Adaptive Security Training API
  slug: adaptive-security-training-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptive-security/openapi/adaptive-security-training-api-openapi.yml
- filename: adaptive-security-users-api-openapi.yml
  format: yaml
  label: Adaptive Security Users API
  slug: adaptive-security-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptive-security/openapi/adaptive-security-users-api-openapi.yml
- filename: adaptive-security-email-security-api-openapi.yml
  format: yaml
  label: Adaptive Security Email Security API
  slug: adaptive-security-email-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptive-security/openapi/adaptive-security-email-security-api-openapi.yml
- filename: adaptive-security-webhooks-api-openapi.yml
  format: yaml
  label: Adaptive Security Webhooks API
  slug: adaptive-security-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptive-security/openapi/adaptive-security-webhooks-api-openapi.yml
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
  domain: adaptivesecurity.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Feb 11 09:43:26 2027 GMT
  host: www.adaptivesecurity.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 23 18:27:53 2027 GMT
  host: developer.adaptivesecurity.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 24 00:45:22 2027 GMT
  host: api.adaptivesecurity.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Adaptive Security Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Adaptive Security, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Adaptive Security
provider_slug: adaptive-security
slug: adaptive-security-domain-security
source_filename: adaptive-security-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.adaptivesecurity.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 09:43:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.adaptivesecurity.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 23 18:27:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.adaptivesecurity.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 24 00:45:22 2027 GMT\n  hsts: null\ndomains:\n- domain: adaptivesecurity.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/adaptive-security/security/adaptive-security-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Security
- Cybersecurity
- Security Awareness Training
- Phishing Simulation
- Deepfake Defense
- AI Governance
- Social-Engineering
- Reporting
- Compliance
---
