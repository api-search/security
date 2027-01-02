---
api_specs:
- filename: konfetti-account-api-openapi.yml
  format: yaml
  label: konfetti Account API
  slug: konfetti-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/konfetti/openapi/konfetti-account-api-openapi.yml
- filename: konfetti-auth-api-openapi.yml
  format: yaml
  label: konfetti Auth API
  slug: konfetti-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/konfetti/openapi/konfetti-auth-api-openapi.yml
- filename: konfetti-catalog-api-openapi.yml
  format: yaml
  label: konfetti Catalog API
  slug: konfetti-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/konfetti/openapi/konfetti-catalog-api-openapi.yml
- filename: konfetti-checkout-api-openapi.yml
  format: yaml
  label: konfetti Checkout API
  slug: konfetti-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/konfetti/openapi/konfetti-checkout-api-openapi.yml
- filename: konfetti-requests-api-openapi.yml
  format: yaml
  label: konfetti Requests API
  slug: konfetti-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/konfetti/openapi/konfetti-requests-api-openapi.yml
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
  dnssec_validated: false
  domain: gokonfetti.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: gokonfetti.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: backoffice.gokonfetti.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: api.gokonfetti.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: konfetti Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for konfetti, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: konfetti
provider_slug: konfetti
slug: konfetti-domain-security
source_filename: konfetti-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gokonfetti.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: false\n- host: backoffice.gokonfetti.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: false\n- host: api.gokonfetti.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: gokonfetti.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/konfetti/security/konfetti-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Marketplace
- Experience
- Booking
- Event
- Workshops
- Ticketing
- Gift Cards
- Travel And Leisure
- Germany
- Commerce
---
