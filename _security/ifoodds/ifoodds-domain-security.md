---
description: ''
domains:
- caa:
  - 0 issue "godaddy.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issue "starfieldtech.com; cansignhttpexchanges=yes"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: ifoodds.com
  spf: true
hosts:
- cert_expires: Jan 17 02:34:12 2027 GMT
  host: www.ifoodds.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: iFoodDS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for iFoodDS, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: iFoodDS
provider_slug: ifoodds
slug: ifoodds-domain-security
source_filename: ifoodds-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ifoodds.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 02:34:12 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: ifoodds.com\n  dnssec: false\n  caa:\n  - 0 issue \"godaddy.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issue \"starfieldtech.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ifoodds/security/ifoodds-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Traceability
- Food Safety
- Software-as-a-Service
- Supply Chain
- FSMA 204
- Food Industry
- Cloud Software
---
