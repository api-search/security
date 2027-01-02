---
api_specs:
- filename: signsealship-closing-passports-api-openapi.yml
  format: yaml
  label: SignSealShip Partner API Closing Passports API
  slug: signsealship-closing-passports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signsealship/openapi/signsealship-closing-passports-api-openapi.yml
- filename: signsealship-closing-rooms-api-openapi.yml
  format: yaml
  label: SignSealShip Partner API Closing Rooms API
  slug: signsealship-closing-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signsealship/openapi/signsealship-closing-rooms-api-openapi.yml
- filename: signsealship-launchpad-analytics-api-openapi.yml
  format: yaml
  label: SignSealShip Partner API Launchpad & Analytics API
  slug: signsealship-launchpad-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signsealship/openapi/signsealship-launchpad-analytics-api-openapi.yml
- filename: signsealship-onboarding-api-openapi.yml
  format: yaml
  label: SignSealShip Partner API Onboarding API
  slug: signsealship-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signsealship/openapi/signsealship-onboarding-api-openapi.yml
- filename: signsealship-orders-api-openapi.yml
  format: yaml
  label: SignSealShip Partner API Orders API
  slug: signsealship-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signsealship/openapi/signsealship-orders-api-openapi.yml
- filename: signsealship-proof-passport-api-openapi.yml
  format: yaml
  label: SignSealShip Partner API Proof Passport API
  slug: signsealship-proof-passport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signsealship/openapi/signsealship-proof-passport-api-openapi.yml
- filename: signsealship-sandbox-api-openapi.yml
  format: yaml
  label: SignSealShip Partner API Sandbox API
  slug: signsealship-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signsealship/openapi/signsealship-sandbox-api-openapi.yml
- filename: signsealship-webhooks-api-openapi.yml
  format: yaml
  label: SignSealShip Partner API Webhooks API
  slug: signsealship-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signsealship/openapi/signsealship-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: signsealship.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 13:29:19 2027 GMT
  host: www.signsealship.com
  hsts: null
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
- cert_expires: Mar  5 13:29:19 2027 GMT
  host: signsealship.com
  hsts: null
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
- cert_expires: Feb  7 00:01:09 2027 GMT
  host: docs.signsealship.com
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SignSealShip Partner API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SignSealShip Partner API, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SignSealShip Partner API
provider_slug: signsealship
slug: signsealship-domain-security
source_filename: signsealship-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.signsealship.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 13:29:19 2027 GMT\n  hsts: null\n- host: signsealship.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 13:29:19 2027 GMT\n  hsts: null\n- host: docs.signsealship.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 00:01:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: signsealship.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/signsealship/security/signsealship-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Notarization
- Remote Online Notarization
- E-Signature
- Document Verification
- Legal Tech
- Real Estate
- Title and Escrow
- Shipping
- A2A
---
