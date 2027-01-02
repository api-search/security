---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: metoxtech.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - docusign
hosts:
- cert_expires: Mar  6 07:44:45 2027 GMT
  host: metoxtech.com
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Metaloxidetechnologies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Metaloxidetechnologies, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Metaloxidetechnologies
provider_slug: metaloxidetechnologies
slug: metaloxidetechnologies-domain-security
source_filename: metaloxidetechnologies-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: metoxtech.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 07:44:45 2027 GMT\n  hsts: true\n  hsts_max_age: 0\ndomains:\n- domain: metoxtech.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - docusign\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/metaloxidetechnologies/security/metaloxidetechnologies-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- HTS wire
- Superconductors
- Energy generation
- Power Delivery
- Data Center
- Artificial Intelligence
- Fusion Energy
---
