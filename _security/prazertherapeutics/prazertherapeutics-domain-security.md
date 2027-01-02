---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: prazertx.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jul  8 01:50:43 2027 GMT
  host: prazertx.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Prazer Therapeutics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Prazer Therapeutics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Prazer Therapeutics
provider_slug: prazertherapeutics
slug: prazertherapeutics-domain-security
source_filename: prazertherapeutics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: prazertx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jul  8 01:50:43 2027 GMT\n  hsts: false\ndomains:\n- domain: prazertx.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prazertherapeutics/security/prazertherapeutics-domain-security.yml
summary_line: TLSv1.2
tags:
- Company
- Biotechnology
- Pharmaceuticals
- Drug Discovery
- Targeted Protein Degradation
- Life Sciences
- South Korea
---
