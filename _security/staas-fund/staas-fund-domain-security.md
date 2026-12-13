---
description: ''
domains:
- caa:
  - 0 iodef "mailto:security@staas.fund"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  dmarc: false
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: true
  domain: staas.fund
  spf: true
hosts:
- cert_expires: Jan 13 02:14:32 2027 GMT
  host: staas.fund
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: StaaS Fund Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for StaaS Fund, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: StaaS Fund
provider_slug: staas-fund
slug: staas-fund-domain-security
source_filename: staas-fund-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: staas.fund\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 02:14:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: staas.fund\n  dnssec: true\n  caa:\n  - 0 iodef \"mailto:security@staas.fund\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/staas-fund/security/staas-fund-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Artificial Intelligence
- Consulting
- Training
- Agents
- Fund
---
