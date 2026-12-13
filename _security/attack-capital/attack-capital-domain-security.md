---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: attack.capital
  spf: false
hosts:
- cert_expires: Feb 26 17:42:54 2027 GMT
  host: attack.capital
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Attack Capital Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Attack Capital, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Attack Capital
provider_slug: attack-capital
slug: attack-capital-domain-security
source_filename: attack-capital-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: attack.capital\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 17:42:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: attack.capital\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/attack-capital/security/attack-capital-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Venture Capital
- Venture Studio
- Startup Studio
- Artificial Intelligence
- Y Combinator
- Investing
---
