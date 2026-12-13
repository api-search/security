---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: fomo.family
  spf: true
hosts:
- cert_expires: Feb 10 09:08:43 2027 GMT
  host: fomo.family
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: FOMO Labs Inc. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FOMO Labs Inc., probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: FOMO Labs Inc.
provider_slug: fomo
slug: fomo-domain-security
source_filename: fomo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fomo.family\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 09:08:43 2027 GMT\n  hsts: false\ndomains:\n- domain: fomo.family\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fomo/security/fomo-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Fintech
- Cryptocurrency
- Trading
- Social Trading
- Web3
- Blockchain
- Mobile
---
