---
api_specs:
- filename: julep-beauty-cart-api-openapi.yml
  format: yaml
  label: Julep Beauty Cart API
  slug: julep-beauty-cart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/julep-beauty/openapi/julep-beauty-cart-api-openapi.yml
- filename: julep-beauty-discovery-api-openapi.yml
  format: yaml
  label: Julep Beauty Discovery API
  slug: julep-beauty-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/julep-beauty/openapi/julep-beauty-discovery-api-openapi.yml
- filename: julep-beauty-search-api-openapi.yml
  format: yaml
  label: Julep Beauty Search API
  slug: julep-beauty-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/julep-beauty/openapi/julep-beauty-search-api-openapi.yml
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
  domain: julep.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - globalsign
  - google
  - microsoft
hosts:
- cert_expires: Feb 26 09:56:51 2027 GMT
  host: www.julep.com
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
- cert_expires: Feb 20 14:40:10 2027 GMT
  host: julep.com
  hsts: true
  hsts_max_age: 7889238
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Julep Beauty Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Julep Beauty, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Julep Beauty
provider_slug: julep-beauty
slug: julep-beauty-domain-security
source_filename: julep-beauty-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.julep.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 09:56:51 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\n- host: julep.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 14:40:10 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\ndomains:\n- domain: julep.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - globalsign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/julep-beauty/security/julep-beauty-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Beauty
- Cosmetics
- Skincare
- Retail
- E-Commerce
- Direct to Consumer
- Shopify
- Agentic Commerce
- Universal Commerce Protocol
---
