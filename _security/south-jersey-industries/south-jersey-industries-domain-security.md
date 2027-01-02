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
  domain: sjindustries.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - miro
hosts:
- cert_expires: Mar 25 23:59:59 2027 GMT
  host: www.sjindustries.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: developer.sjindustries.com
  https: false
  https_record:
    present: false
- host: api.sjindustries.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: South Jersey Industries Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for South Jersey Industries, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: South Jersey Industries
provider_slug: south-jersey-industries
slug: south-jersey-industries-domain-security
source_filename: south-jersey-industries-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sjindustries.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.sjindustries.com\n  https_record:\n    present: false\n  https: false\n- host: api.sjindustries.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: sjindustries.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/south-jersey-industries/security/south-jersey-industries-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Utilities
- Natural Gas
- Energy
---
