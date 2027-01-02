---
api_specs:
- filename: delivery-hero-authentication-api-openapi.yml
  format: yaml
  label: Delivery Hero Authentication API
  slug: delivery-hero-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivery-hero/openapi/delivery-hero-authentication-api-openapi.yml
- filename: delivery-hero-callback-api-openapi.yml
  format: yaml
  label: Delivery Hero Callback API
  slug: delivery-hero-callback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivery-hero/openapi/delivery-hero-callback-api-openapi.yml
- filename: delivery-hero-ordersestimation-api-openapi.yml
  format: yaml
  label: Delivery Hero OrdersEstimation API
  slug: delivery-hero-ordersestimation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivery-hero/openapi/delivery-hero-ordersestimation-api-openapi.yml
- filename: delivery-hero-ordersmanagement-api-openapi.yml
  format: yaml
  label: Delivery Hero OrdersManagement API
  slug: delivery-hero-ordersmanagement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivery-hero/openapi/delivery-hero-ordersmanagement-api-openapi.yml
- filename: delivery-hero-outlets-api-openapi.yml
  format: yaml
  label: Delivery Hero Outlets API
  slug: delivery-hero-outlets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivery-hero/openapi/delivery-hero-outlets-api-openapi.yml
- filename: delivery-hero-proofs-api-openapi.yml
  format: yaml
  label: Delivery Hero Proofs API
  slug: delivery-hero-proofs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivery-hero/openapi/delivery-hero-proofs-api-openapi.yml
- filename: delivery-hero-riderposition-api-openapi.yml
  format: yaml
  label: Delivery Hero RiderPosition API
  slug: delivery-hero-riderposition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivery-hero/openapi/delivery-hero-riderposition-api-openapi.yml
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
  domain: deliveryhero.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: deliveryhero.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 22 07:19:31 2027 GMT
  host: deliveryhero.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.2
- cert_expires: Feb 16 08:34:28 2027 GMT
  host: on-demand-rider-docs.deliveryhero.io
  hsts: false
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
- cert_expires: Feb 16 08:34:28 2027 GMT
  host: ondemand-api-glovoapp.deliveryhero.io
  hsts: null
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
name: Delivery Hero Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Delivery Hero, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Delivery Hero
provider_slug: delivery-hero
slug: delivery-hero-domain-security
source_filename: delivery-hero-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: deliveryhero.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 22 07:19:31 2027 GMT\n  hsts: null\n- host: on-demand-rider-docs.deliveryhero.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 08:34:28 2027 GMT\n  hsts: false\n- host: ondemand-api-glovoapp.deliveryhero.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 08:34:28 2027 GMT\n  hsts: null\ndomains:\n- domain: deliveryhero.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - adobe\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: deliveryhero.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/delivery-hero/security/delivery-hero-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Company
- Technology
- Food Delivery
- Logistics
- Quick Commerce
- Last Mile Delivery
- On-Demand
- Order
- Restaurant
- Delivery
---
