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
  domain: mt.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
  - twilio
hosts:
- cert_expires: Jun 12 23:59:59 2027 GMT
  host: www.mt.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: developer.mt.com
  https: false
  https_record:
    present: false
- host: api.mt.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Mettler-Toledo International Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mettler-Toledo International, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Mettler-Toledo International
provider_slug: mettler-toledo
slug: mettler-toledo-domain-security
source_filename: mettler-toledo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mt.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 12 23:59:59 2027 GMT\n  hsts: null\n- host: developer.mt.com\n  https_record:\n    present: false\n  https: false\n- host: api.mt.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: mt.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - twilio\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mettler-toledo/security/mettler-toledo-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Laboratory
- Instruments
- Precision
- Fortune 1000
---
