---
api_specs:
- filename: kamera-ichi-com-auth-api-openapi.yml
  format: yaml
  label: Kamera-ichi 器材市集 Auth API
  slug: kamera-ichi-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kamera-ichi-com/openapi/kamera-ichi-com-auth-api-openapi.yml
- filename: kamera-ichi-com-system-api-openapi.yml
  format: yaml
  label: Kamera-ichi 器材市集 System API
  slug: kamera-ichi-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kamera-ichi-com/openapi/kamera-ichi-com-system-api-openapi.yml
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
  domain: kamera-ichi.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 31 15:18:06 2027 GMT
  host: kamera-ichi.com
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Kamera-ichi 器材市集 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kamera-ichi 器材市集, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Kamera-ichi 器材市集
provider_slug: kamera-ichi-com
slug: kamera-ichi-com-domain-security
source_filename: kamera-ichi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kamera-ichi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 15:18:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: kamera-ichi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kamera-ichi-com/security/kamera-ichi-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Marketplace
- Photography
- Secondhand
- Taiwan
---
