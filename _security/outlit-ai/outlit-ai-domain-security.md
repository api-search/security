---
api_specs:
- filename: outlit-ai-feedback-api-openapi.yml
  format: yaml
  label: Outlit Feedback API
  slug: outlit-ai-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outlit-ai/openapi/outlit-ai-feedback-api-openapi.yml
- filename: outlit-ai-i-api-openapi.yml
  format: yaml
  label: Outlit I API
  slug: outlit-ai-i-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outlit-ai/openapi/outlit-ai-i-api-openapi.yml
- filename: outlit-ai-tools-api-openapi.yml
  format: yaml
  label: Outlit Tools API
  slug: outlit-ai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outlit-ai/openapi/outlit-ai-tools-api-openapi.yml
- filename: outlit-ai-validate-api-key-api-openapi.yml
  format: yaml
  label: Outlit Validate Api Key API
  slug: outlit-ai-validate-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outlit-ai/openapi/outlit-ai-validate-api-key-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: outlit.ai
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 17 22:41:00 2027 GMT
  host: www.outlit.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 08:05:12 2027 GMT
  host: docs.outlit.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 12:47:21 2027 GMT
  host: app.outlit.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Outlit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Outlit, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Outlit
provider_slug: outlit-ai
slug: outlit-ai-domain-security
source_filename: outlit-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.outlit.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 22:41:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.outlit.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 08:05:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.outlit.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 12:47:21 2027 GMT\n  hsts: null\ndomains:\n- domain: outlit.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n\
  \  txt_verifications:\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/outlit-ai/security/outlit-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Customer Success
- Software-as-a-Service
- Integration Platform
- Y Combinator
---
