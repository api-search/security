---
api_specs:
- filename: rakuten-ichibagt-api-openapi.yml
  format: yaml
  label: Rakuten Ichibagt API
  slug: rakuten-ichibagt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rakuten/openapi/rakuten-ichibagt-api-openapi.yml
- filename: rakuten-ichibams-api-openapi.yml
  format: yaml
  label: Rakuten Ichibams API
  slug: rakuten-ichibams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rakuten/openapi/rakuten-ichibams-api-openapi.yml
- filename: rakuten-ichibaranking-api-openapi.yml
  format: yaml
  label: Rakuten Ichibaranking API
  slug: rakuten-ichibaranking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rakuten/openapi/rakuten-ichibaranking-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: rakuten.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: rakuten.co.jp
  spf: true
hosts:
- cert_expires: Jun 22 23:59:59 2027 GMT
  host: global.rakuten.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jun 22 23:59:59 2027 GMT
  host: webservice.rakuten.co.jp
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 28 05:45:11 2027 GMT
  host: app.rakuten.co.jp
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Rakuten Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rakuten, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Rakuten
provider_slug: rakuten
slug: rakuten-domain-security
source_filename: rakuten-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: global.rakuten.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 22 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: webservice.rakuten.co.jp\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 22 23:59:59 2027 GMT\n  hsts: null\n- host: app.rakuten.co.jp\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 05:45:11 2027 GMT\n  hsts: null\ndomains:\n- domain: rakuten.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n- domain: rakuten.co.jp\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rakuten/security/rakuten-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Commerce
- Travel
- Books
- Recipes
- Golf
- Japan
- Fintech
- Telecommunications
- Rakuten Web Services
---
