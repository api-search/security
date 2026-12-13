---
description: ''
domains:
- caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: appliedsystems.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: myappliedproducts.com
  spf: true
hosts:
- cert_expires: Mar  2 10:13:06 2027 GMT
  host: www.appliedsystems.com
  hsts: true
  hsts_max_age: 15768000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  2 06:42:33 2027 GMT
  host: devcenter.myappliedproducts.com
  hsts: true
  hsts_max_age: 86400
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  2 06:42:33 2027 GMT
  host: api.myappliedproducts.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Applied Systems Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Applied Systems, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Applied Systems
provider_slug: applied-systems
slug: applied-systems-domain-security
source_filename: applied-systems-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.appliedsystems.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 10:13:06 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: devcenter.myappliedproducts.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 06:42:33 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: api.myappliedproducts.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 06:42:33 2027 GMT\n  hsts: null\ndomains:\n- domain: appliedsystems.com\n  dnssec: false\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n- domain: myappliedproducts.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc:\
  \ true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/applied-systems/security/applied-systems-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Insurance
- Insurtech
- Agency Management
- Applied Epic
- CRM
- Policy Management
---
