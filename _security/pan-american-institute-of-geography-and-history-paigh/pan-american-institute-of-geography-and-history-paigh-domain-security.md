---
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
  domain: ipgh.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Mar  4 09:55:54 2027 GMT
  host: www.ipgh.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pan American Institute of Geography and History (PAIGH) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pan American Institute of Geography and History (PAIGH), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Pan American Institute of Geography and History (PAIGH)
provider_slug: pan-american-institute-of-geography-and-history-paigh
slug: pan-american-institute-of-geography-and-history-paigh-domain-security
source_filename: pan-american-institute-of-geography-and-history-paigh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ipgh.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 09:55:54 2027 GMT\n  hsts: false\ndomains:\n- domain: ipgh.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pan-american-institute-of-geography-and-history-paigh/security/pan-american-institute-of-geography-and-history-paigh-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Geography
- History
- Research
- Education
---
