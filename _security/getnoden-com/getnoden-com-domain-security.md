---
api_specs:
- filename: getnoden-com-listings-api-openapi.yml
  format: yaml
  label: Noden Listings API
  slug: getnoden-com-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getnoden-com/openapi/getnoden-com-listings-api-openapi.yml
- filename: getnoden-com-operators-api-openapi.yml
  format: yaml
  label: Noden Operators API
  slug: getnoden-com-operators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getnoden-com/openapi/getnoden-com-operators-api-openapi.yml
- filename: getnoden-com-orders-api-openapi.yml
  format: yaml
  label: Noden Orders API
  slug: getnoden-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getnoden-com/openapi/getnoden-com-orders-api-openapi.yml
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
  domain: getnoden.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 20 05:22:30 2027 GMT
  host: getnoden.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 08:38:15 2027 GMT
  host: shop.getnoden.com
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
name: Noden Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Noden, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Noden
provider_slug: getnoden-com
slug: getnoden-com-domain-security
source_filename: getnoden-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getnoden.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 05:22:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: shop.getnoden.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 08:38:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: getnoden.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getnoden-com/security/getnoden-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Marketplace
- Bitcoin
- Lightning
- Agents
- Company
---
