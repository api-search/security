---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ssusc.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  9 15:23:42 2027 GMT
  host: www.ssusc.org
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
name: SS United States Conservancy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SS United States Conservancy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: SS United States Conservancy
provider_slug: ssunitedstatesconservancy
slug: ssunitedstatesconservancy-domain-security
source_filename: ssunitedstatesconservancy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ssusc.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 15:23:42 2027 GMT\n  hsts: true\n  hsts_max_age: 0\ndomains:\n- domain: ssusc.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ssunitedstatesconservancy/security/ssunitedstatesconservancy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Non-Profit
- Historic Preservation
- Maritime History
- Museums
- Cultural Heritage
---
