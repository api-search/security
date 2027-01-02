---
api_specs:
- filename: pitney-bowes-address-api-openapi.yml
  format: yaml
  label: Pitney Bowes Address API
  slug: pitney-bowes-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pitney-bowes/openapi/pitney-bowes-address-api-openapi.yml
- filename: pitney-bowes-manifests-api-openapi.yml
  format: yaml
  label: Pitney Bowes Manifests API
  slug: pitney-bowes-manifests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pitney-bowes/openapi/pitney-bowes-manifests-api-openapi.yml
- filename: pitney-bowes-pickups-api-openapi.yml
  format: yaml
  label: Pitney Bowes Pickups API
  slug: pitney-bowes-pickups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pitney-bowes/openapi/pitney-bowes-pickups-api-openapi.yml
- filename: pitney-bowes-rating-api-openapi.yml
  format: yaml
  label: Pitney Bowes Rating API
  slug: pitney-bowes-rating-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pitney-bowes/openapi/pitney-bowes-rating-api-openapi.yml
- filename: pitney-bowes-reports-api-openapi.yml
  format: yaml
  label: Pitney Bowes Reports API
  slug: pitney-bowes-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pitney-bowes/openapi/pitney-bowes-reports-api-openapi.yml
- filename: pitney-bowes-shipments-api-openapi.yml
  format: yaml
  label: Pitney Bowes Shipments API
  slug: pitney-bowes-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pitney-bowes/openapi/pitney-bowes-shipments-api-openapi.yml
- filename: pitney-bowes-tracking-api-openapi.yml
  format: yaml
  label: Pitney Bowes Tracking API
  slug: pitney-bowes-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pitney-bowes/openapi/pitney-bowes-tracking-api-openapi.yml
- filename: pitney-bowes-oauth-api-openapi.yml
  format: yaml
  label: Pitney Bowes OAUTH API
  slug: pitney-bowes-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pitney-bowes/openapi/pitney-bowes-oauth-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: pitneybowes.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - facebook
  - globalsign
  - google
  - postman
hosts:
- cert_expires: Apr 21 23:59:59 2027 GMT
  host: pitneybowes.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar  8 23:59:59 2027 GMT
  host: docs.shippingapi.pitneybowes.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar  9 23:59:59 2027 GMT
  host: shipping-api.pitneybowes.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Pitney Bowes Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pitney Bowes, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=reject).'
provider_name: Pitney Bowes
provider_slug: pitney-bowes
slug: pitney-bowes-domain-security
source_filename: pitney-bowes-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pitneybowes.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 21 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.shippingapi.pitneybowes.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  8 23:59:59 2027 GMT\n  hsts: false\n- host: shipping-api.pitneybowes.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: pitneybowes.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - facebook\n  - globalsign\n  - google\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/pitney-bowes/security/pitney-bowes-domain-security.yml
summary_line: TLSv1.2 · HSTS · DNSSEC · DMARC
tags:
- Mailing
- Shipping
- Fortune 1000
---
