---
api_specs:
- filename: downloads
  format: yaml
  label: SIX bLink API
  slug: blink-api
  spec_type: Postman
  url: https://docs.blink.six-group.com/docs/downloads
- filename: six-group-card-management-api-openapi.yml
  format: yaml
  label: SIX Debi X API
  slug: debix-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/six-group/openapi/six-group-card-management-api-openapi.yml
- filename: six-group-3ds-authentication-api-openapi.yml
  format: yaml
  label: SIX debiX Auth Provider API
  slug: debix-auth-provider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/six-group/openapi/six-group-3ds-authentication-api-openapi.yml
- filename: six-group-iban-api-openapi.yml
  format: yaml
  label: Swiss Bank Master API
  slug: swiss-bank-master-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/six-group/openapi/six-group-iban-api-openapi.yml
- filename: six-group-status-api-openapi.yml
  format: yaml
  label: SIC Service Status API
  slug: sic-service-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/six-group/openapi/six-group-status-api-openapi.yml
- filename: six-group-calendar-api-openapi.yml
  format: yaml
  label: SIC Clearing Day Calendar API
  slug: sic-clearing-day-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/six-group/openapi/six-group-calendar-api-openapi.yml
- filename: six-group-detailedsettlementinformation-api-openapi.yml
  format: yaml
  label: Settlement Info Reporting API
  slug: settlement-info-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/six-group/openapi/six-group-detailedsettlementinformation-api-openapi.yml
- filename: six-group-3-ds-api-openapi.yml
  format: yaml
  label: SIX 3 DS API
  slug: six-group-3-ds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/six-group/openapi/six-group-3-ds-api-openapi.yml
- filename: six-group-bank-master-api-openapi.yml
  format: yaml
  label: SIX Bank Master API
  slug: six-group-bank-master-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/six-group/openapi/six-group-bank-master-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "awstrust.com"
  - 0 issue "amazontrust.com"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "pki.goog"
  - 0 issue "swisssign.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: six-group.com
  mta_sts: true
  mx: 8
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
  - openai
hosts:
- cert_expires: May 23 10:46:58 2027 GMT
  host: www.six-group.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 23 10:34:04 2027 GMT
  host: developer.six-group.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 18 23:59:59 2027 GMT
  host: docs.blink.six-group.com
  hsts: true
  hsts_max_age: 10886400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SIX Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SIX, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: SIX
provider_slug: six-group
slug: six-group-domain-security
source_filename: six-group-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.six-group.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 23 10:46:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.six-group.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 23 10:34:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.blink.six-group.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 18 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 10886400\ndomains:\n- domain: six-group.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"swisssign.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - adobe\n  - anthropic\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  - openai\n  mx: 8\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/six-group/security/six-group-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Finance
- Market Data
- Stocks
- Reference Data
- Corporate Actions
- Real-Time
- Exchange
- Open Banking
- Payments
- Switzerland
---
