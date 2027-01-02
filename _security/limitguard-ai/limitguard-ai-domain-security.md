---
api_specs:
- filename: limitguard-ai-entity-api-openapi.yml
  format: yaml
  label: Limitguard Entity API
  slug: limitguard-ai-entity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/limitguard-ai/openapi/limitguard-ai-entity-api-openapi.yml
- filename: limitguard-ai-risk-api-openapi.yml
  format: yaml
  label: Limitguard Risk API
  slug: limitguard-ai-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/limitguard-ai/openapi/limitguard-ai-risk-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:compliance@limitguard.ai"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: limitguard.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb  6 12:36:08 2027 GMT
  host: limitguard.ai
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
- cert_expires: Jan 24 17:55:53 2027 GMT
  host: docs.limitguard.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 12:36:08 2027 GMT
  host: api.limitguard.ai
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Limitguard Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Limitguard, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Limitguard
provider_slug: limitguard-ai
slug: limitguard-ai-domain-security
source_filename: limitguard-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: limitguard.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 12:36:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.limitguard.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 17:55:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.limitguard.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 12:36:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: limitguard.ai\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\
  \n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:compliance@limitguard.ai\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/limitguard-ai/security/limitguard-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Lead Validation
- Data Verification
- Software-as-a-Service
- Europe
---
