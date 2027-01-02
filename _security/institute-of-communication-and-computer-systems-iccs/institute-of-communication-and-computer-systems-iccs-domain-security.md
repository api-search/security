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
  domain: iccs.gr
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 20 19:33:53 2027 GMT
  host: i-sense.iccs.gr
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Institute of Communication and Computer Systems (ICCS) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Institute of Communication and Computer Systems (ICCS), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Institute of Communication and Computer Systems (ICCS)
provider_slug: institute-of-communication-and-computer-systems-iccs
slug: institute-of-communication-and-computer-systems-iccs-domain-security
source_filename: institute-of-communication-and-computer-systems-iccs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: i-sense.iccs.gr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 19:33:53 2027 GMT\n  hsts: false\ndomains:\n- domain: iccs.gr\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/institute-of-communication-and-computer-systems-iccs/security/institute-of-communication-and-computer-systems-iccs-domain-security.yml
summary_line: TLSv1.3
tags:
- Research
- Education
- Engineering
- Innovation
- Greece
---
