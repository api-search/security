---
api_specs:
- filename: florist-one-affiliate-api-openapi.yml
  format: yaml
  label: Florist One Affiliate API
  slug: florist-one-affiliate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/florist-one/openapi/florist-one-affiliate-api-openapi.yml
- filename: florist-one-flowershop-api-openapi.yml
  format: yaml
  label: Florist One FlowerShop API
  slug: florist-one-flowershop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/florist-one/openapi/florist-one-flowershop-api-openapi.yml
- filename: florist-one-giftbaskets-api-openapi.yml
  format: yaml
  label: Florist One GiftBaskets API
  slug: florist-one-giftbaskets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/florist-one/openapi/florist-one-giftbaskets-api-openapi.yml
- filename: florist-one-shopping-cart-api-openapi.yml
  format: yaml
  label: Florist One Shopping Cart API
  slug: florist-one-shopping-cart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/florist-one/openapi/florist-one-shopping-cart-api-openapi.yml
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
  domain: floristone.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 19 23:59:59 2027 GMT
  host: www.floristone.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Florist One Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Florist One, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Florist One
provider_slug: florist-one
slug: florist-one-domain-security
source_filename: florist-one-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.floristone.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: floristone.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/florist-one/security/florist-one-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Delivery
- E-Commerce
- Florists
- Flowers
- Gifts
---
