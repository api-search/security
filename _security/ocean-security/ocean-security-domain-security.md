---
api_specs:
- filename: ocean-security-metrics-api-openapi.yml
  format: yaml
  label: Ocean Security Metrics API
  slug: ocean-security-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocean-security/openapi/ocean-security-metrics-api-openapi.yml
- filename: ocean-security-settings-api-openapi.yml
  format: yaml
  label: Ocean Security Settings API
  slug: ocean-security-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocean-security/openapi/ocean-security-settings-api-openapi.yml
- filename: ocean-security-sonar-api-openapi.yml
  format: yaml
  label: Ocean Security Sonar API
  slug: ocean-security-sonar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocean-security/openapi/ocean-security-sonar-api-openapi.yml
- filename: ocean-security-threats-api-openapi.yml
  format: yaml
  label: Ocean Security Threats API
  slug: ocean-security-threats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocean-security/openapi/ocean-security-threats-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "amazon.com"
  - 0 issue "starfieldtech.com"
  - 0 issue "godaddy.com"
  - 0 issue "pki.goog"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: ocean.security
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Feb 13 13:35:30 2027 GMT
  host: ocean.security
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 08:35:28 2027 GMT
  host: docs.ocean.security
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 11:52:10 2027 GMT
  host: api.ocean.security
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ocean Security Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ocean Security, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Ocean Security
provider_slug: ocean-security
slug: ocean-security-domain-security
source_filename: ocean-security-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ocean.security\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 13:35:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.ocean.security\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 08:35:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.ocean.security\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 11:52:10 2027 GMT\n  hsts: null\ndomains:\n- domain: ocean.security\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"starfieldtech.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n \
  \ - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ocean-security/security/ocean-security-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Security
- Email Security
- Cybersecurity
- Phishing
- Threat Detection
- Email
- Anti-Phishing
- Artificial Intelligence
- Threat Intelligence
---
