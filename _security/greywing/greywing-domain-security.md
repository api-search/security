---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: grey-wing.com
  spf: true
hosts:
- cert_expires: Feb 18 05:27:10 2027 GMT
  host: www.grey-wing.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Greywing Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Greywing, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Greywing
provider_slug: greywing
slug: greywing-domain-security
source_filename: greywing-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.grey-wing.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 05:27:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: grey-wing.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/greywing/security/greywing-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Maritime
- Shipping
- Crew Management
- Artificial Intelligence
- Generative AI
- Logistics
---
