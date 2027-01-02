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
  domain: iconplc.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 12 01:27:03 2027 GMT
  host: www.iconplc.com
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PRA Health Sciences Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PRA Health Sciences, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: PRA Health Sciences
provider_slug: pra-health-sciences
slug: pra-health-sciences-domain-security
source_filename: pra-health-sciences-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.iconplc.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 01:27:03 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\ndomains:\n- domain: iconplc.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pra-health-sciences/security/pra-health-sciences-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Clinical Trials
- Contract Research Organization
- CRO
- Life Sciences
- Pharmaceuticals
- Biotechnology
- Healthcare
- Defunct
- Acquired
---
