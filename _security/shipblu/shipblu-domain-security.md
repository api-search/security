---
api_specs:
- filename: shipblu-cash-collections-api-openapi.yml
  format: yaml
  label: ShipBlu Cash Collections API
  slug: shipblu-cash-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipblu/openapi/shipblu-cash-collections-api-openapi.yml
- filename: shipblu-cities-api-openapi.yml
  format: yaml
  label: ShipBlu Cities API
  slug: shipblu-cities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipblu/openapi/shipblu-cities-api-openapi.yml
- filename: shipblu-delivery-orders-api-openapi.yml
  format: yaml
  label: ShipBlu Delivery Orders API
  slug: shipblu-delivery-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipblu/openapi/shipblu-delivery-orders-api-openapi.yml
- filename: shipblu-exchanges-api-openapi.yml
  format: yaml
  label: ShipBlu Exchanges API
  slug: shipblu-exchanges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipblu/openapi/shipblu-exchanges-api-openapi.yml
- filename: shipblu-governorates-api-openapi.yml
  format: yaml
  label: ShipBlu Governorates API
  slug: shipblu-governorates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipblu/openapi/shipblu-governorates-api-openapi.yml
- filename: shipblu-orders-api-openapi.yml
  format: yaml
  label: ShipBlu Orders API
  slug: shipblu-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipblu/openapi/shipblu-orders-api-openapi.yml
- filename: shipblu-pickup-points-api-openapi.yml
  format: yaml
  label: ShipBlu Pickup Points API
  slug: shipblu-pickup-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipblu/openapi/shipblu-pickup-points-api-openapi.yml
- filename: shipblu-pricing-api-openapi.yml
  format: yaml
  label: ShipBlu Pricing API
  slug: shipblu-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipblu/openapi/shipblu-pricing-api-openapi.yml
- filename: shipblu-return-points-api-openapi.yml
  format: yaml
  label: ShipBlu Return Points API
  slug: shipblu-return-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipblu/openapi/shipblu-return-points-api-openapi.yml
- filename: shipblu-returns-api-openapi.yml
  format: yaml
  label: ShipBlu Returns API
  slug: shipblu-returns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipblu/openapi/shipblu-returns-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: shipblu.com
  mta_sts: false
  mx: 3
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
- cert_expires: Feb 20 18:09:10 2027 GMT
  host: www.shipblu.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ShipBlu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ShipBlu, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ShipBlu
provider_slug: shipblu
slug: shipblu-domain-security
source_filename: shipblu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.shipblu.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 18:09:10 2027 GMT\n  hsts: false\ndomains:\n- domain: shipblu.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shipblu/security/shipblu-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Logistics
- Shipping
- Delivery
- E-Commerce
- Cash on Delivery
- Egypt
- Webhook
---
