---
api_specs:
- filename: channelape-0b2d6f2b-4676-40b4-9588-2a4c93f6b250-api-openapi.yml
  format: yaml
  label: ChannelApe 0B2D6F2B 4676 40B4 9588 2A4C93F6B250 API
  slug: channelape-0b2d6f2b-4676-40b4-9588-2a4c93f6b250-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/channelape/openapi/channelape-0b2d6f2b-4676-40b4-9588-2a4c93f6b250-api-openapi.yml
- filename: channelape-6f7402b4-e75c-4573-b3b4-3139dc1b733d-api-openapi.yml
  format: yaml
  label: ChannelApe 6F7402B4 E75C 4573 B3B4 3139Dc1B733D API
  slug: channelape-6f7402b4-e75c-4573-b3b4-3139dc1b733d-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/channelape/openapi/channelape-6f7402b4-e75c-4573-b3b4-3139dc1b733d-api-openapi.yml
- filename: channelape-channelape-api-api-openapi.yml
  format: yaml
  label: ChannelApe ChannelApe API
  slug: channelape-channelape-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/channelape/openapi/channelape-channelape-api-api-openapi.yml
- filename: channelape-inventory-item-quantity-adjustments-api-openapi.yml
  format: yaml
  label: ChannelApe Inventory Item Quantity Adjustments API
  slug: channelape-inventory-item-quantity-adjustments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/channelape/openapi/channelape-inventory-item-quantity-adjustments-api-openapi.yml
- filename: channelape-rest-api-openapi.yml
  format: yaml
  label: ChannelApe Rest API
  slug: channelape-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/channelape/openapi/channelape-rest-api-openapi.yml
- filename: channelape-suppliers-api-openapi.yml
  format: yaml
  label: ChannelApe Suppliers API
  slug: channelape-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/channelape/openapi/channelape-suppliers-api-openapi.yml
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
  domain: channelape.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: channelape.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 20 20:43:03 2027 GMT
  host: www.channelape.com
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
- cert_expires: Jan 23 08:58:17 2027 GMT
  host: dev.channelape.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.channelape.io
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ChannelApe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ChannelApe, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ChannelApe
provider_slug: channelape
slug: channelape-domain-security
source_filename: channelape-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.channelape.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:43:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dev.channelape.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 08:58:17 2027 GMT\n  hsts: false\n- host: api.channelape.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: channelape.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: channelape.io\n  dnssec: false\n  caa:\
  \ []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/channelape/security/channelape-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Inventory
- Wholesale
- Retail
---
