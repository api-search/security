---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: justappraised.com
  spf: true
hosts:
- cert_expires: May  8 23:59:59 2027 GMT
  host: www.justappraised.com
  hsts: true
  hsts_max_age: 86400
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Just Appraised Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Just Appraised, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Just Appraised
provider_slug: just-appraised
slug: just-appraised-domain-security
source_filename: just-appraised-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.justappraised.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\ndomains:\n- domain: justappraised.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/just-appraised/security/just-appraised-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- GovTech
- Local Government
- Property Assessment
- Artificial Intelligence
- Document Automation
- Property Tax
---
