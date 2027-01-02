---
api_specs:
- filename: telkomsel-consent-management-api-openapi.yml
  format: yaml
  label: Telkomsel Consent Management API
  slug: telkomsel-consent-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telkomsel/openapi/telkomsel-consent-management-api-openapi.yml
- filename: telkomsel-identity-verification-api-openapi.yml
  format: yaml
  label: Telkomsel Identity Verification API
  slug: telkomsel-identity-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telkomsel/openapi/telkomsel-identity-verification-api-openapi.yml
- filename: telkomsel-location-api-openapi.yml
  format: yaml
  label: Telkomsel Location API
  slug: telkomsel-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telkomsel/openapi/telkomsel-location-api-openapi.yml
- filename: telkomsel-scoring-and-insights-api-openapi.yml
  format: yaml
  label: Telkomsel Scoring and Insights API
  slug: telkomsel-scoring-and-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telkomsel/openapi/telkomsel-scoring-and-insights-api-openapi.yml
- filename: telkomsel-sim-swap-api-openapi.yml
  format: yaml
  label: Telkomsel SIM Swap API
  slug: telkomsel-sim-swap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telkomsel/openapi/telkomsel-sim-swap-api-openapi.yml
- filename: telkomsel-sms-api-openapi.yml
  format: yaml
  label: Telkomsel SMS API
  slug: telkomsel-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telkomsel/openapi/telkomsel-sms-api-openapi.yml
- filename: telkomsel-subscriber-check-api-openapi.yml
  format: yaml
  label: Telkomsel Subscriber Check API
  slug: telkomsel-subscriber-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telkomsel/openapi/telkomsel-subscriber-check-api-openapi.yml
- filename: telkomsel-ussd-api-openapi.yml
  format: yaml
  label: Telkomsel USSD API
  slug: telkomsel-ussd-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telkomsel/openapi/telkomsel-ussd-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: telkomsel.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: May  8 23:59:59 2027 GMT
  host: www.telkomsel.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 22 23:59:59 2027 GMT
  host: digihub.telkomsel.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 23:59:59 2027 GMT
  host: api.digitalcore.telkomsel.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Telkomsel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Telkomsel, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Telkomsel
provider_slug: telkomsel
slug: telkomsel-domain-security
source_filename: telkomsel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.telkomsel.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: digihub.telkomsel.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 22 23:59:59 2027 GMT\n  hsts: false\n- host: api.digitalcore.telkomsel.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: telkomsel.com\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/telkomsel/security/telkomsel-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Telecommunications
- Indonesia
- SMS
- Mobile Network
- CPaaS
- Network APIs
- Identity Verification
---
