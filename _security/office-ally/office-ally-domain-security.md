---
api_specs:
- filename: office-ally-claim-status-api-openapi.yml
  format: yaml
  label: Office Ally Claim Status API
  slug: office-ally-claim-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/office-ally/openapi/office-ally-claim-status-api-openapi.yml
- filename: office-ally-dental-claims-api-openapi.yml
  format: yaml
  label: Office Ally Dental Claims API
  slug: office-ally-dental-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/office-ally/openapi/office-ally-dental-claims-api-openapi.yml
- filename: office-ally-eligibility-benefits-api-openapi.yml
  format: yaml
  label: Office Ally Eligibility & Benefits API
  slug: office-ally-eligibility-benefits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/office-ally/openapi/office-ally-eligibility-benefits-api-openapi.yml
- filename: office-ally-institutional-claims-api-openapi.yml
  format: yaml
  label: Office Ally Institutional Claims API
  slug: office-ally-institutional-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/office-ally/openapi/office-ally-institutional-claims-api-openapi.yml
- filename: office-ally-professional-claims-api-openapi.yml
  format: yaml
  label: Office Ally Professional Claims API
  slug: office-ally-professional-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/office-ally/openapi/office-ally-professional-claims-api-openapi.yml
- filename: office-ally-realtime-api-openapi.yml
  format: yaml
  label: Office Ally Real Time API
  slug: office-ally-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/office-ally/openapi/office-ally-realtime-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: officeally.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - postman
  - twilio
hosts:
- cert_expires: Feb 12 16:45:14 2027 GMT
  host: cms.officeally.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Office Ally Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Office Ally, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Office Ally
provider_slug: office-ally
slug: office-ally-domain-security
source_filename: office-ally-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cms.officeally.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 16:45:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: officeally.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - postman\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n \
  \   published: false\n"
source_yaml_url: https://artifacts.apis.io/office-ally/security/office-ally-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Healthcare
- EDI
- Clearinghouse
- Revenue Cycle Management
- Insurance Eligibility
- Medical Claims
- X12
- HIPAA
---
