---
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: felho.hu
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 17 13:48:09 2027 GMT
  host: felho.hu
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Felhő — Magyar üzleti infrastruktúra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Felhő — Magyar üzleti infrastruktúra, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Felhő — Magyar üzleti infrastruktúra
provider_slug: felh-magyar-zleti-infrastrukt-ra
slug: felh-magyar-zleti-infrastrukt-ra-domain-security
source_filename: felh-magyar-zleti-infrastrukt-ra-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: felho.hu\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 13:48:09 2027 GMT\n  hsts: false\ndomains:\n- domain: felho.hu\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/felh-magyar-zleti-infrastrukt-ra/security/felh-magyar-zleti-infrastrukt-ra-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company Data
- Business Verification
- Domains
- WHOIS/RDAP
- Hungary
- Registry Data
- Financial Data
---
