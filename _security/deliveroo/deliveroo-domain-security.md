---
api_specs:
- filename: deliveroo-catalogue-api-openapi.yml
  format: yaml
  label: Deliveroo Catalogue API
  slug: catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deliveroo/openapi/deliveroo-catalogue-api-openapi.yml
- filename: deliveroo-picking-api-openapi.yml
  format: yaml
  label: Deliveroo Picking API
  slug: picking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deliveroo/openapi/deliveroo-picking-api-openapi.yml
- filename: deliveroo-deliveries-api-openapi.yml
  format: yaml
  label: Deliveroo Deliveries API
  slug: deliveroo-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deliveroo/openapi/deliveroo-deliveries-api-openapi.yml
- filename: deliveroo-menus-api-openapi.yml
  format: yaml
  label: Deliveroo Menus API
  slug: deliveroo-menus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deliveroo/openapi/deliveroo-menus-api-openapi.yml
- filename: deliveroo-opening-hours-api-openapi.yml
  format: yaml
  label: Deliveroo Opening Hours API
  slug: deliveroo-opening-hours-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deliveroo/openapi/deliveroo-opening-hours-api-openapi.yml
- filename: deliveroo-orders-api-openapi.yml
  format: yaml
  label: Deliveroo Orders API
  slug: deliveroo-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deliveroo/openapi/deliveroo-orders-api-openapi.yml
- filename: deliveroo-pricing-api-openapi.yml
  format: yaml
  label: Deliveroo Pricing API
  slug: deliveroo-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deliveroo/openapi/deliveroo-pricing-api-openapi.yml
- filename: deliveroo-quotes-api-openapi.yml
  format: yaml
  label: Deliveroo Quotes API
  slug: deliveroo-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deliveroo/openapi/deliveroo-quotes-api-openapi.yml
- filename: deliveroo-sync-status-api-openapi.yml
  format: yaml
  label: Deliveroo Sync Status API
  slug: deliveroo-sync-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deliveroo/openapi/deliveroo-sync-status-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: deliveroo.co.uk
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - dropbox
  - facebook
  - github
  - globalsign
  - google
  - microsoft
  - miro
  - openai
  - stripe
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: deliveroo.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - dropbox
  - facebook
  - globalsign
  - google
  - microsoft
  - miro
  - openai
  - stripe
hosts:
- cert_expires: Feb 23 20:01:07 2027 GMT
  host: deliveroo.co.uk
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
- cert_expires: Jan 28 01:43:36 2027 GMT
  host: api-docs.deliveroo.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb 27 13:33:30 2027 GMT
  host: api.developers.deliveroo.com
  hsts: null
  https: true
  https_record:
    alpn:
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
name: Deliveroo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Deliveroo, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Deliveroo
provider_slug: deliveroo
slug: deliveroo-domain-security
source_filename: deliveroo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: deliveroo.co.uk\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 20:01:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-docs.deliveroo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 01:43:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.developers.deliveroo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 13:33:30 2027 GMT\n  hsts: null\ndomains:\n- domain: deliveroo.co.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n\
  \  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  - facebook\n  - github\n  - globalsign\n  - google\n  - microsoft\n  - miro\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: deliveroo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  - facebook\n  - globalsign\n  - google\n  - microsoft\n  - miro\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/deliveroo/security/deliveroo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Food Delivery
- Grocery
- Marketplace
- Logistics
- Restaurant
- Delivery
---
