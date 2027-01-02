---
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:security@vectary.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 128 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vectary.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Feb  1 04:15:32 2027 GMT
  host: www.vectary.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 13:37:54 2027 GMT
  host: help.vectary.com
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
- cert_expires: Feb  1 04:15:32 2027 GMT
  host: app.vectary.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Vectary Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vectary, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Vectary
provider_slug: vectary
slug: vectary-domain-security
source_filename: vectary-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.vectary.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 04:15:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: help.vectary.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 13:37:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.vectary.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 04:15:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: vectary.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:security@vectary.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\
  \n  - 128 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vectary/security/vectary-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Design Tech
- 3D Design
- Augmented Reality
- 3D Configurator
- Product Visualization
- E-Commerce
---
