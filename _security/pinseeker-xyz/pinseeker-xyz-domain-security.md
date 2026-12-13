---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: pinseeker.xyz
  spf: true
hosts:
- cert_expires: Jan  4 15:45:26 2027 GMT
  host: pinseeker.xyz
  hsts: true
  hsts_max_age: 31556926
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pin Seeker Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pin Seeker, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Pin Seeker
provider_slug: pinseeker-xyz
slug: pinseeker-xyz-domain-security
source_filename: pinseeker-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pinseeker.xyz\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 15:45:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: pinseeker.xyz\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pinseeker-xyz/security/pinseeker-xyz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Golf
- Artificial Intelligence
- Search
- Tee Times
- Platform
---
