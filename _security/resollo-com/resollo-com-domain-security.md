---
api_specs:
- filename: resollo-com-orders-api-openapi.yml
  format: yaml
  label: Resollo Orders API
  slug: resollo-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resollo-com/openapi/resollo-com-orders-api-openapi.yml
- filename: resollo-com-products-api-openapi.yml
  format: yaml
  label: Resollo Products API
  slug: resollo-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resollo-com/openapi/resollo-com-products-api-openapi.yml
- filename: resollo-com-seller-status-api-openapi.yml
  format: yaml
  label: Resollo Seller Status API
  slug: resollo-com-seller-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resollo-com/openapi/resollo-com-seller-status-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: resollo.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 21 07:05:37 2027 GMT
  host: www.resollo.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 07:05:37 2027 GMT
  host: resollo.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Resollo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Resollo, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Resollo
provider_slug: resollo-com
slug: resollo-com-domain-security
source_filename: resollo-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.resollo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 07:05:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: resollo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 07:05:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: resollo.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/resollo-com/security/resollo-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Marketplace
- Artificial Intelligence
- Auctions
- Fixed‑price sales
---
