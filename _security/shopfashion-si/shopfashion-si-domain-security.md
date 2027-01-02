---
api_specs:
- filename: shopfashion-si-agent-tryon-api-openapi.yml
  format: yaml
  label: ShopFashion.si Agent Tryon API
  slug: shopfashion-si-agent-tryon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopfashion-si/openapi/shopfashion-si-agent-tryon-api-openapi.yml
- filename: shopfashion-si-bundle-api-openapi.yml
  format: yaml
  label: ShopFashion.si Bundle API
  slug: shopfashion-si-bundle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopfashion-si/openapi/shopfashion-si-bundle-api-openapi.yml
- filename: shopfashion-si-shop-api-openapi.yml
  format: yaml
  label: ShopFashion.si Shop API
  slug: shopfashion-si-shop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopfashion-si/openapi/shopfashion-si-shop-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: shopfashion.si
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pages.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  8 06:13:00 2027 GMT
  host: shopfashion.si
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
- cert_expires: Mar  7 21:16:00 2027 GMT
  host: shopfashion-si.pages.dev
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
name: ShopFashion.si Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ShopFashion.si, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: ShopFashion.si
provider_slug: shopfashion-si
slug: shopfashion-si-domain-security
source_filename: shopfashion-si-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shopfashion.si\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 06:13:00 2027 GMT\n  hsts: false\n- host: shopfashion-si.pages.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 21:16:00 2027 GMT\n  hsts: false\ndomains:\n- domain: shopfashion.si\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: pages.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n\
  \  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shopfashion-si/security/shopfashion-si-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- Fashion
- Concierge
- Affiliates
- Personalization
---
