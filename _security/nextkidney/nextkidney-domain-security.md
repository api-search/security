---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: nextkidney.com
  spf: true
hosts:
- cert_expires: Jan 25 21:00:49 2027 GMT
  host: nextkidney.com
  hsts: true
  hsts_max_age: 16000000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Nextkidney Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nextkidney, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Nextkidney
provider_slug: nextkidney
slug: nextkidney-domain-security
source_filename: nextkidney-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nextkidney.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 21:00:49 2027 GMT\n  hsts: true\n  hsts_max_age: 16000000\ndomains:\n- domain: nextkidney.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nextkidney/security/nextkidney-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Healthcare
- Medical Devices
- Home Hemodialysis
- Neokidney
- Dutch
---
