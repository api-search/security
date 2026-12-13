---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: true
  domain: biteninja.com
  spf: false
hosts:
- cert_expires: Feb  3 09:26:39 2027 GMT
  host: www.biteninja.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Bite Ninja Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bite Ninja, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=none).'
provider_name: Bite Ninja
provider_slug: bite-ninja
slug: bite-ninja-domain-security
source_filename: bite-ninja-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.biteninja.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 09:26:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: biteninja.com\n  dnssec: true\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bite-ninja/security/bite-ninja-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Remote Work
- Restaurant Tech
- Staffing
- Artificial Intelligence
---
