---
api_specs:
- filename: routific-fix-api-openapi.yml
  format: yaml
  label: Routific Fix API
  slug: routific-fix-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routific/openapi/routific-fix-api-openapi.yml
- filename: routific-jobs-api-openapi.yml
  format: yaml
  label: Routific Jobs API
  slug: routific-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routific/openapi/routific-jobs-api-openapi.yml
- filename: routific-pdp-api-openapi.yml
  format: yaml
  label: Routific PDP API
  slug: routific-pdp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routific/openapi/routific-pdp-api-openapi.yml
- filename: routific-vrp-api-openapi.yml
  format: yaml
  label: Routific VRP API
  slug: routific-vrp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routific/openapi/routific-vrp-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "ssl.com"
  - 0 iodef "mailto:devs@routific.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: routific.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
hosts:
- cert_expires: Jan 25 11:54:35 2027 GMT
  host: www.routific.com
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
- cert_expires: Feb 11 08:00:50 2027 GMT
  host: routific.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 17:56:36 2027 GMT
  host: docs.routific.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Routific Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Routific, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Routific
provider_slug: routific
slug: routific-domain-security
source_filename: routific-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.routific.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 11:54:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: routific.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 08:00:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.routific.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 17:56:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: routific.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"letsencrypt.org\"\
  \n  - 0 issue \"pki.goog\"\n  - 0 issue \"ssl.com\"\n  - 0 iodef \"mailto:devs@routific.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/routific/security/routific-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Route Optimization
- VRP
- Pickup and Delivery
- Logistics
- Last Mile Delivery
- Delivery
- Fleet Management
- Dispatch
- Delivery Management
---
