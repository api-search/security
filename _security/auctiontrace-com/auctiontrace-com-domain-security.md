---
api_specs:
- filename: auctiontrace-com-buyer-client-api-openapi.yml
  format: yaml
  label: AuctionTrace Buyer Client API
  slug: auctiontrace-com-buyer-client-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auctiontrace-com/openapi/auctiontrace-com-buyer-client-api-openapi.yml
- filename: auctiontrace-com-buyer-kit-api-openapi.yml
  format: yaml
  label: AuctionTrace Buyer Kit API
  slug: auctiontrace-com-buyer-kit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auctiontrace-com/openapi/auctiontrace-com-buyer-kit-api-openapi.yml
- filename: auctiontrace-com-catalog-api-openapi.yml
  format: yaml
  label: AuctionTrace Catalog API
  slug: auctiontrace-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auctiontrace-com/openapi/auctiontrace-com-catalog-api-openapi.yml
- filename: auctiontrace-com-datasets-api-openapi.yml
  format: yaml
  label: AuctionTrace Datasets API
  slug: auctiontrace-com-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auctiontrace-com/openapi/auctiontrace-com-datasets-api-openapi.yml
- filename: auctiontrace-com-healthz-api-openapi.yml
  format: yaml
  label: AuctionTrace Healthz API
  slug: auctiontrace-com-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auctiontrace-com/openapi/auctiontrace-com-healthz-api-openapi.yml
- filename: auctiontrace-com-human-checkout-api-openapi.yml
  format: yaml
  label: AuctionTrace Human Checkout API
  slug: auctiontrace-com-human-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auctiontrace-com/openapi/auctiontrace-com-human-checkout-api-openapi.yml
- filename: auctiontrace-com-human-interest-api-openapi.yml
  format: yaml
  label: AuctionTrace Human Interest API
  slug: auctiontrace-com-human-interest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auctiontrace-com/openapi/auctiontrace-com-human-interest-api-openapi.yml
- filename: auctiontrace-com-human-offers-api-openapi.yml
  format: yaml
  label: AuctionTrace Human Offers API
  slug: auctiontrace-com-human-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auctiontrace-com/openapi/auctiontrace-com-human-offers-api-openapi.yml
- filename: auctiontrace-com-human-orders-api-openapi.yml
  format: yaml
  label: AuctionTrace Human Orders API
  slug: auctiontrace-com-human-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auctiontrace-com/openapi/auctiontrace-com-human-orders-api-openapi.yml
- filename: auctiontrace-com-offer-feedback-api-openapi.yml
  format: yaml
  label: AuctionTrace Offer Feedback API
  slug: auctiontrace-com-offer-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auctiontrace-com/openapi/auctiontrace-com-offer-feedback-api-openapi.yml
- filename: auctiontrace-com-outcome-assessment-api-openapi.yml
  format: yaml
  label: AuctionTrace Outcome Assessment API
  slug: auctiontrace-com-outcome-assessment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auctiontrace-com/openapi/auctiontrace-com-outcome-assessment-api-openapi.yml
- filename: auctiontrace-com-trade-list-api-openapi.yml
  format: yaml
  label: AuctionTrace Trade List API
  slug: auctiontrace-com-trade-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auctiontrace-com/openapi/auctiontrace-com-trade-list-api-openapi.yml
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
  domain: auctiontrace.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 23 16:43:51 2027 GMT
  host: auctiontrace.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 17:29:22 2027 GMT
  host: api.auctiontrace.com
  hsts: false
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AuctionTrace Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AuctionTrace, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: AuctionTrace
provider_slug: auctiontrace-com
slug: auctiontrace-com-domain-security
source_filename: auctiontrace-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: auctiontrace.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 16:43:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.auctiontrace.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 17:29:22 2027 GMT\n  hsts: false\ndomains:\n- domain: auctiontrace.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/auctiontrace-com/security/auctiontrace-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Trading
- Analytics
- Finance
- ES-Strategy
---
