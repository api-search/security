---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: gnc.com
  spf: true
hosts:
- cert_expires: Mar  9 17:56:20 2027 GMT
  host: www.gnc.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GNC Holdings Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GNC Holdings, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: GNC Holdings
provider_slug: gnc-holdings
slug: gnc-holdings-domain-security
source_filename: gnc-holdings-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gnc.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 17:56:20 2027 GMT\n  hsts: null\ndomains:\n- domain: gnc.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gnc-holdings/security/gnc-holdings-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Diet
- Health
- Nutrition
- Retail
- Sports Nutrition
- Supplements
- Vitamins
- Wellness
- Fortune 1000
---
