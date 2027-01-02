---
api_specs:
- filename: answeringservicecare-com-batch-api-openapi.yml
  format: yaml
  label: answeringservicecare-com Batch API
  slug: answeringservicecare-com-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/answeringservicecare-com/openapi/answeringservicecare-com-batch-api-openapi.yml
- filename: answeringservicecare-com-company-api-openapi.yml
  format: yaml
  label: answeringservicecare-com Company API
  slug: answeringservicecare-com-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/answeringservicecare-com/openapi/answeringservicecare-com-company-api-openapi.yml
- filename: answeringservicecare-com-content-api-openapi.yml
  format: yaml
  label: answeringservicecare-com Content API
  slug: answeringservicecare-com-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/answeringservicecare-com/openapi/answeringservicecare-com-content-api-openapi.yml
- filename: answeringservicecare-com-offerings-api-openapi.yml
  format: yaml
  label: answeringservicecare-com Offerings API
  slug: answeringservicecare-com-offerings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/answeringservicecare-com/openapi/answeringservicecare-com-offerings-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h3
      - h2
      target: answeringservicecare.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: answeringservicecare.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - hubspot
  - openai
  - stripe
hosts:
- cert_expires: Jan 17 19:59:20 2027 GMT
  host: answeringservicecare.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: answeringservicecare-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for answeringservicecare-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: answeringservicecare-com
provider_slug: answeringservicecare-com
slug: answeringservicecare-com-domain-security
source_filename: answeringservicecare-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: answeringservicecare.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 19:59:20 2027 GMT\n  hsts: null\ndomains:\n- domain: answeringservicecare.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - hubspot\n  - openai\n  - stripe\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n\
  \    index:\n    - target: answeringservicecare.com\n      alpn:\n      - h3\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/answeringservicecare-com/security/answeringservicecare-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Telephony
- Call Center
- Virtual Answering
- Customer Service
- Communications
---
