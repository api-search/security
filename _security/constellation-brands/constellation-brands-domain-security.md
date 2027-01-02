---
api_specs:
- filename: constellation-brands-bottleshots-api-openapi.yml
  format: yaml
  label: Constellation Brands BottleShots API
  slug: constellation-brands-bottleshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/constellation-brands/openapi/constellation-brands-bottleshots-api-openapi.yml
- filename: constellation-brands-hotsheets-api-openapi.yml
  format: yaml
  label: Constellation Brands HotSheets API
  slug: constellation-brands-hotsheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/constellation-brands/openapi/constellation-brands-hotsheets-api-openapi.yml
- filename: constellation-brands-items-api-openapi.yml
  format: yaml
  label: Constellation Brands Items API
  slug: constellation-brands-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/constellation-brands/openapi/constellation-brands-items-api-openapi.yml
- filename: constellation-brands-neckhangers-api-openapi.yml
  format: yaml
  label: Constellation Brands NeckHangers API
  slug: constellation-brands-neckhangers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/constellation-brands/openapi/constellation-brands-neckhangers-api-openapi.yml
- filename: constellation-brands-recipes-api-openapi.yml
  format: yaml
  label: Constellation Brands Recipes API
  slug: constellation-brands-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/constellation-brands/openapi/constellation-brands-recipes-api-openapi.yml
- filename: constellation-brands-shelftalkers-api-openapi.yml
  format: yaml
  label: Constellation Brands ShelfTalkers API
  slug: constellation-brands-shelftalkers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/constellation-brands/openapi/constellation-brands-shelftalkers-api-openapi.yml
- filename: constellation-brands-tastingnotes-api-openapi.yml
  format: yaml
  label: Constellation Brands TastingNotes API
  slug: constellation-brands-tastingnotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/constellation-brands/openapi/constellation-brands-tastingnotes-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "zerossl.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cbrands.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - google
  - miro
hosts:
- cert_expires: Mar  7 08:43:51 2027 GMT
  host: www.cbrands.com
  hsts: true
  hsts_max_age: 7889238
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
- host: dev.cbrands.com
  https: false
  https_record:
    present: false
- host: api.cbrands.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Constellation Brands Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Constellation Brands, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Constellation Brands
provider_slug: constellation-brands
slug: constellation-brands-domain-security
source_filename: constellation-brands-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cbrands.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 08:43:51 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\n- host: dev.cbrands.com\n  https_record:\n    present: false\n  https: false\n- host: api.cbrands.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: cbrands.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"zerossl.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - google\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/constellation-brands/security/constellation-brands-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Alcohol
- Beer
- Beverages
- Digital Assets
- Fortune 500
- Spirits
- Wine
- Food and Beverage
---
