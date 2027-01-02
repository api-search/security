---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: true
  domain: motifneuro.tech
  spf: true
hosts:
- cert_expires: Jan 25 01:01:26 2027 GMT
  host: www.motifneuro.tech
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Motif Neurotech Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Motif Neurotech, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Motif Neurotech
provider_slug: motif-neurotech
slug: motif-neurotech-domain-security
source_filename: motif-neurotech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.motifneuro.tech\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 01:01:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: motifneuro.tech\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/motif-neurotech/security/motif-neurotech-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Neurotechnology
- Brain-Computer Interface
- Mental Health
- Wearable Devices
---
