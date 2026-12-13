---
description: ''
domains:
- caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-11-23'
    index:
    - alpn:
      - h2
      target: mcp.seaworthy.io
    published: true
  dnssec: true
  domain: seaworthy.io
  spf: true
hosts:
- cert_expires: Feb 20 21:59:00 2027 GMT
  host: seaworthy.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Seaworthy Insurance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Seaworthy Insurance, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Seaworthy Insurance
provider_slug: seaworthy-io
slug: seaworthy-io-domain-security
source_filename: seaworthy-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: seaworthy.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 21:59:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: seaworthy.io\n  dnssec: true\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-23'\n    published: true\n    index:\n    - target: mcp.seaworthy.io\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/seaworthy-io/security/seaworthy-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Insurance
- Disability
- Brokerage
- Financial Services
- United States
---
