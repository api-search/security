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
  dnssec: true
  dnssec_validated: true
  domain: warriormetcoal.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Jan 26 03:35:12 2027 GMT
  host: www.warriormetcoal.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: developer.warriormetcoal.com
  https: false
  https_record:
    present: false
- host: api.warriormetcoal.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Warrior Met Coal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Warrior Met Coal, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Warrior Met Coal
provider_slug: warrior-met-coal
slug: warrior-met-coal-domain-security
source_filename: warrior-met-coal-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.warriormetcoal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 03:35:12 2027 GMT\n  hsts: false\n- host: developer.warriormetcoal.com\n  https_record:\n    present: false\n  https: false\n- host: api.warriormetcoal.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: warriormetcoal.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/warrior-met-coal/security/warrior-met-coal-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Coal
- Mining
- Steel
---
