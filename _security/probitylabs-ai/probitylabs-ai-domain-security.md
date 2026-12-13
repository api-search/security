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
  dmarc: false
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: probitylabs.ai
  spf: true
hosts:
- cert_expires: Jan 27 05:14:33 2027 GMT
  host: probitylabs.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Probity Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Probity Labs, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Probity Labs
provider_slug: probitylabs-ai
slug: probitylabs-ai-domain-security
source_filename: probitylabs-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: probitylabs.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 05:14:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: probitylabs.ai\n  dnssec: false\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/probitylabs-ai/security/probitylabs-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Finance
- Cryptocurrency
- Risk Management
- Compliance
- Artificial Intelligence
---
