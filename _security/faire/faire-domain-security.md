---
api_specs:
- filename: faire-external-api-oauth2-api-openapi.yml
  format: yaml
  label: Faire External Api Oauth2 API
  slug: faire-external-api-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/faire/openapi/faire-external-api-oauth2-api-openapi.yml
- filename: faire-products-api-openapi.yml
  format: yaml
  label: Faire Products API
  slug: faire-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/faire/openapi/faire-products-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: faire.com
  spf: true
hosts:
- cert_expires: Jan 27 15:55:09 2027 GMT
  host: www.faire.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 27 15:55:09 2027 GMT
  host: developers.faire.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Faire Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Faire, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Faire
provider_slug: faire
slug: faire-domain-security
source_filename: faire-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.faire.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 15:55:09 2027 GMT\n  hsts: null\n- host: developers.faire.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 15:55:09 2027 GMT\n  hsts: null\ndomains:\n- domain: faire.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/faire/security/faire-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Marketplace
- Wholesale
- Retail
- E-Commerce
- B2B
---
