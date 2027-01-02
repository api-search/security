---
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
  domain: crowncork.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - docusign
  - microsoft
hosts:
- cert_expires: Mar 13 11:11:01 2027 GMT
  host: www.crowncork.com
  hsts: true
  hsts_max_age: 1000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Crown Holdings Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Crown Holdings, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Crown Holdings
provider_slug: crown
slug: crown-domain-security
source_filename: crown-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.crowncork.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 11:11:01 2027 GMT\n  hsts: true\n  hsts_max_age: 1000\ndomains:\n- domain: crowncork.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - docusign\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/crown/security/crown-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Aerosol Cans
- Beverage Cans
- Closures
- Consumer Goods
- Food Cans
- Manufacturing
- Metal Packaging
- Packaging
- Protective Packaging
- Specialty Packaging
- Sustainability
- Transit Packaging
- Fortune 500
---
