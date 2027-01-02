---
api_specs:
- filename: hopper-com-analytics-api-openapi.yml
  format: yaml
  label: Hopper Analytics API
  slug: hopper-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopper-com/openapi/hopper-com-analytics-api-openapi.yml
- filename: hopper-com-authentication-api-openapi.yml
  format: yaml
  label: Hopper Authentication API
  slug: hopper-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopper-com/openapi/hopper-com-authentication-api-openapi.yml
- filename: hopper-com-cancel-for-any-reason-cfar-api-openapi.yml
  format: yaml
  label: Hopper Cancel For Any Reason (CFAR) API
  slug: hopper-com-cancel-for-any-reason-cfar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopper-com/openapi/hopper-com-cancel-for-any-reason-cfar-api-openapi.yml
- filename: hopper-com-disruption-guarantee-dg-api-openapi.yml
  format: yaml
  label: Hopper Disruption Guarantee (DG) API
  slug: hopper-com-disruption-guarantee-dg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopper-com/openapi/hopper-com-disruption-guarantee-dg-api-openapi.yml
- filename: hopper-com-sessions-api-openapi.yml
  format: yaml
  label: Hopper Sessions API
  slug: hopper-com-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopper-com/openapi/hopper-com-sessions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazonaws.com"
  - 0 issue "pki.goog"
  - 0 issue "letsencrypt.org"
  - 0 issue "entrust.net"
  - 0 iodef "mailto:caa-alerts@hopper.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: hopper.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 20 03:34:18 2027 GMT
  host: www.hopper.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 10:05:24 2027 GMT
  host: airlines-api.hopper.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 03:34:18 2027 GMT
  host: hopper.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Hopper Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hopper, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=quarantine).'
provider_name: Hopper
provider_slug: hopper-com
slug: hopper-com-domain-security
source_filename: hopper-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hopper.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 03:34:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: airlines-api.hopper.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 10:05:24 2027 GMT\n  hsts: null\n- host: hopper.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 03:34:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: hopper.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"entrust.net\"\n  - 0 iodef \"mailto:caa-alerts@hopper.com\"\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hopper-com/security/hopper-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Travel
- Travel Fintech
- Price Prediction
- Cancel For Any Reason
- Disruption Guarantee
- Price Freeze
- Airlines
- Hotels
- Car Rental
- Vacation Rentals
- Ancillary Revenue
- B2B
- Loyalty
- AI Agents
---
