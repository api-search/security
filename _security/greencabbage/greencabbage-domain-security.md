---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: greencabbage.com
  spf: true
hosts:
- cert_expires: Jan 31 23:00:50 2027 GMT
  host: greencabbage.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Green Cabbage Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Green Cabbage, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Green Cabbage
provider_slug: greencabbage
slug: greencabbage-domain-security
source_filename: greencabbage-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: greencabbage.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 23:00:50 2027 GMT\n  hsts: false\ndomains:\n- domain: greencabbage.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/greencabbage/security/greencabbage-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Procurement
- Intelligence
- Supplier Intelligence
- Commercial Intelligence
- Renewals
- Invoice Automation
- Training
---
