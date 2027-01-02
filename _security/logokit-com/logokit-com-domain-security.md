---
api_specs:
- filename: logokit-com-brand-api-api-openapi.yml
  format: yaml
  label: logokit-com Brand API
  slug: logokit-com-brand-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logokit-com/openapi/logokit-com-brand-api-api-openapi.yml
- filename: logokit-com-crypto-logo-api-api-openapi.yml
  format: yaml
  label: logokit-com Crypto Logo API
  slug: logokit-com-crypto-logo-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logokit-com/openapi/logokit-com-crypto-logo-api-api-openapi.yml
- filename: logokit-com-logo-api-api-openapi.yml
  format: yaml
  label: logokit-com Logo API
  slug: logokit-com-logo-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logokit-com/openapi/logokit-com-logo-api-api-openapi.yml
- filename: logokit-com-stock-logo-api-api-openapi.yml
  format: yaml
  label: logokit-com Stock Logo API
  slug: logokit-com-stock-logo-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logokit-com/openapi/logokit-com-stock-logo-api-api-openapi.yml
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
  domain: logokit.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 15:54:51 2027 GMT
  host: logokit.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Mar 17 02:48:53 2027 GMT
  host: docs.logokit.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 15:54:51 2027 GMT
  host: api.logokit.com
  hsts: true
  hsts_max_age: 63072000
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
name: logokit-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for logokit-com, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: logokit-com
provider_slug: logokit-com
slug: logokit-com-domain-security
source_filename: logokit-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: logokit.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 15:54:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.logokit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 02:48:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.logokit.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 15:54:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: logokit.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/logokit-com/security/logokit-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Logo
- Branding
- Data
---
