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
  domain: ai2robotics.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  7 18:09:03 2027 GMT
  host: ai2robotics.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 18:09:03 2027 GMT
  host: docs.ai2robotics.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Ai²robotics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ai²robotics, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Ai²robotics
provider_slug: ai2robotics
slug: ai2robotics-domain-security
source_filename: ai2robotics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ai2robotics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 18:09:03 2027 GMT\n  hsts: false\n- host: docs.ai2robotics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 18:09:03 2027 GMT\n  hsts: false\ndomains:\n- domain: ai2robotics.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ai2robotics/security/ai2robotics-domain-security.yml
summary_line: TLSv1.3
tags:
- Robotics
- Artificial Intelligence
- AGI
- Manufacturing
- Shenzhen
---
