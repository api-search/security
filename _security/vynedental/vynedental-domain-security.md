---
api_specs:
- filename: vynedental-eligibility-api-openapi.yml
  format: yaml
  label: Vyne Dental Eligibility and Benefits API (Onederful)
  slug: eligibility-and-benefits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vynedental/openapi/vynedental-eligibility-api-openapi.yml
- filename: vynedental-async-api-openapi.yml
  format: yaml
  label: Vyne Dental Async API
  slug: vynedental-async-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vynedental/openapi/vynedental-async-api-openapi.yml
- filename: vynedental-edi-api-openapi.yml
  format: yaml
  label: Vyne Dental EDI API
  slug: vynedental-edi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vynedental/openapi/vynedental-edi-api-openapi.yml
- filename: vynedental-eligibility-response-api-openapi.yml
  format: yaml
  label: Vyne Dental Eligibility Response API
  slug: vynedental-eligibility-response-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vynedental/openapi/vynedental-eligibility-response-api-openapi.yml
- filename: vynedental-eligibility-status-api-openapi.yml
  format: yaml
  label: Vyne Dental Eligibility Status API
  slug: vynedental-eligibility-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vynedental/openapi/vynedental-eligibility-status-api-openapi.yml
- filename: vynedental-enhanced-eligibility-api-openapi.yml
  format: yaml
  label: Vyne Dental Enhanced Eligibility API
  slug: vynedental-enhanced-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vynedental/openapi/vynedental-enhanced-eligibility-api-openapi.yml
- filename: vynedental-oauth2-api-openapi.yml
  format: yaml
  label: Vyne Dental Oauth2 API
  slug: vynedental-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vynedental/openapi/vynedental-oauth2-api-openapi.yml
- filename: vynedental-well-known-api-openapi.yml
  format: yaml
  label: Vyne Dental .well Known API
  slug: vynedental-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vynedental/openapi/vynedental-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vynedental.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - notion
  - openai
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
  domain: onederful.co
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 07:00:42 2027 GMT
  host: vynedental.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 23:59:59 2027 GMT
  host: developers.onederful.co
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 23:59:59 2027 GMT
  host: production.onederful.co
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Vyne Dental Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vyne Dental, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Vyne Dental
provider_slug: vynedental
slug: vynedental-domain-security
source_filename: vynedental-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vynedental.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 07:00:42 2027 GMT\n  hsts: false\n- host: developers.onederful.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 23:59:59 2027 GMT\n  hsts: false\n- host: production.onederful.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: vynedental.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - notion\n  - openai\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: onederful.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vynedental/security/vynedental-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Dental
- Healthcare
- Insurance
- Eligibility
- Claims
- EDI
- Payments
---
