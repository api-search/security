---
api_specs:
- filename: hitchpin-instant-invoice-share-api-openapi.yml
  format: yaml
  label: HitchPin Instant Invoice Share API
  slug: hitchpin-instant-invoice-share-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hitchpin/openapi/hitchpin-instant-invoice-share-api-openapi.yml
- filename: hitchpin-instant-invoices-api-openapi.yml
  format: yaml
  label: HitchPin Instant Invoices API
  slug: hitchpin-instant-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hitchpin/openapi/hitchpin-instant-invoices-api-openapi.yml
- filename: hitchpin-rendering-api-openapi.yml
  format: yaml
  label: HitchPin Rendering API
  slug: hitchpin-rendering-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hitchpin/openapi/hitchpin-rendering-api-openapi.yml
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
  domain: hitchpin.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: May 29 09:10:24 2027 GMT
  host: www.hitchpin.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 24 23:59:59 2027 GMT
  host: apiv2.hitchpin.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- host: apiv2.sandbox.hitchpin.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: HitchPin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HitchPin, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: HitchPin
provider_slug: hitchpin
slug: hitchpin-domain-security
source_filename: hitchpin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hitchpin.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 09:10:24 2027 GMT\n  hsts: false\n- host: apiv2.hitchpin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 24 23:59:59 2027 GMT\n  hsts: null\n- host: apiv2.sandbox.hitchpin.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: hitchpin.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hitchpin/security/hitchpin-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Marketplace
- Agriculture
- Livestock
- Hay and Forage
- Farm Equipment
- Invoicing
- Payments
- Rural
---
