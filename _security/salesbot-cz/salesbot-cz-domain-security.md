---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: true
  domain: salesbot.cz
  spf: true
hosts:
- cert_expires: Dec 31 10:51:19 2026 GMT
  host: salesbot.cz
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Salesbot.cz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Salesbot.cz, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Salesbot.cz
provider_slug: salesbot-cz
slug: salesbot-cz-domain-security
source_filename: salesbot-cz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: salesbot.cz\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 31 10:51:19 2026 GMT\n  hsts: false\ndomains:\n- domain: salesbot.cz\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/salesbot-cz/security/salesbot-cz-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- B2B
- Sales Automation
- Artificial Intelligence
- LinkedIn
- Czech Republic
- Platform
---
