---
description: ''
domains:
- caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: wilddoo.us
  spf: true
hosts:
- cert_expires: Jan 26 01:12:35 2027 GMT
  host: wilddoo.us
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tahoe Data Connector (Wild Do Ó Consultancy) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tahoe Data Connector (Wild Do Ó Consultancy), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Tahoe Data Connector (Wild Do Ó Consultancy)
provider_slug: wilddoo-us
slug: wilddoo-us-domain-security
source_filename: wilddoo-us-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wilddoo.us\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 01:12:35 2027 GMT\n  hsts: false\ndomains:\n- domain: wilddoo.us\n  dnssec: false\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wilddoo-us/security/wilddoo-us-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- MCP
- Public Data
- Government Data
- Economic Data
- SEC Form D
- Census
- Read Only
---
