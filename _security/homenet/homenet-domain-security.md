---
api_specs:
- filename: homenet-openapi-generated.yml
  format: yaml
  label: HomeNet (Cox Automotive) API
  slug: homenet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/homenet/openapi/_ae-authored/homenet-openapi-generated.yml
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
  domain: homenetauto.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Jan 27 10:15:36 2027 GMT
  host: homenetauto.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 18 07:07:28 2027 GMT
  host: developer.homenetauto.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: HomeNet (Cox Automotive) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HomeNet (Cox Automotive), probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: HomeNet (Cox Automotive)
provider_slug: homenet
slug: homenet-domain-security
source_filename: homenet-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: homenetauto.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 10:15:36 2027 GMT\n  hsts: false\n- host: developer.homenetauto.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 18 07:07:28 2027 GMT\n  hsts: false\ndomains:\n- domain: homenetauto.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/homenet/security/homenet-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Automotive
- Digital Merchandising
- Dealer Solutions
- Cox Automotive
---
