---
api_specs:
- filename: icon-aircraft-store-api-openapi.yml
  format: yaml
  label: Shop ICON Storefront API
  slug: icon-aircraft-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/icon-aircraft/openapi/icon-aircraft-store-api-openapi.yml
- filename: icon-aircraft-search-api-openapi.yml
  format: yaml
  label: ICON Aircraft Search API
  slug: icon-aircraft-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/icon-aircraft/openapi/icon-aircraft-search-api-openapi.yml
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
  domain: iconaircraft.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: myshopify.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb  1 06:52:42 2027 GMT
  host: www.iconaircraft.com
  hsts: true
  hsts_max_age: 64072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 07:55:24 2027 GMT
  host: store.iconaircraft.com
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
- cert_expires: Feb  1 14:54:56 2027 GMT
  host: iconaircraft.myshopify.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ICON Aircraft Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ICON Aircraft, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ICON Aircraft
provider_slug: icon-aircraft
slug: icon-aircraft-domain-security
source_filename: icon-aircraft-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.iconaircraft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 06:52:42 2027 GMT\n  hsts: true\n  hsts_max_age: 64072000\n- host: store.iconaircraft.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 07:55:24 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\n- host: iconaircraft.myshopify.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 14:54:56 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\ndomains:\n- domain: iconaircraft.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx:\
  \ 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: myshopify.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/icon-aircraft/security/icon-aircraft-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Aerospace
- Aviation
- Aircraft Manufacturing
- Light Sport Aircraft
- Seaplanes
- General Aviation
- Flight Training
- Manufacturing
- Consumer Products
- E-Commerce
- Content
- Agentic Commerce
---
