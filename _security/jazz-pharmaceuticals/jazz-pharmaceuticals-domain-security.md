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
  domain: jazzpharma.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - atlassian
  - docusign
  - microsoft
  - miro
hosts:
- cert_expires: Jun 12 23:59:59 2027 GMT
  host: www.jazzpharma.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: developer.jazzpharma.com
  https: false
  https_record:
    present: false
- host: api.jazzpharma.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Jazz Pharmaceuticals Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jazz Pharmaceuticals, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Jazz Pharmaceuticals
provider_slug: jazz-pharmaceuticals
slug: jazz-pharmaceuticals-domain-security
source_filename: jazz-pharmaceuticals-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.jazzpharma.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 12 23:59:59 2027 GMT\n  hsts: false\n- host: developer.jazzpharma.com\n  https_record:\n    present: false\n  https: false\n- host: api.jazzpharma.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: jazzpharma.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - atlassian\n  - docusign\n  - microsoft\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jazz-pharmaceuticals/security/jazz-pharmaceuticals-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Pharmaceuticals
- Neuroscience
---
