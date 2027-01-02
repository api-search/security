---
description: ''
domains:
- caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: impact-drones.com
  spf: true
hosts:
- cert_expires: Jan 23 22:15:29 2027 GMT
  host: www.impact-drones.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: IMPACT Drones Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IMPACT Drones, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: IMPACT Drones
provider_slug: impact-drones
slug: impact-drones-domain-security
source_filename: impact-drones-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.impact-drones.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 22:15:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: impact-drones.com\n  dnssec: false\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/impact-drones/security/impact-drones-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Drone Security
- Air Defense
- Critical Infrastructure
- Software-as-a-Service
---
