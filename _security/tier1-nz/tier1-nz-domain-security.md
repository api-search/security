---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: true
  domain: tier1.nz
  spf: true
hosts:
- cert_expires: Jan  2 22:04:34 2027 GMT
  host: tier1.nz
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tier1 Technical Ltd Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tier1 Technical Ltd, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Tier1 Technical Ltd
provider_slug: tier1-nz
slug: tier1-nz-domain-security
source_filename: tier1-nz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tier1.nz\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  2 22:04:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tier1.nz\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tier1-nz/security/tier1-nz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Managed IT
- Cybersecurity
- Microsoft 365
- New Zealand
- IT Services
---
