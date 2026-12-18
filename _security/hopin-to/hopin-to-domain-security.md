---
api_specs:
- filename: hopin-to-openapi.yml
  format: yaml
  label: RingCentral Events API (formerly Hopin)
  slug: ringcentral-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopin-to/openapi/hopin-to-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "amazon.com"
  - 0 issuewild "awstrust.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: hopin.com
  spf: true
hosts:
- cert_expires: Feb  9 10:03:39 2027 GMT
  host: hopin.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Hopin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hopin, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Hopin
provider_slug: hopin-to
slug: hopin-to-domain-security
source_filename: hopin-to-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hopin.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 10:03:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: hopin.com\n  dnssec: false\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"awstrust.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hopin-to/security/hopin-to-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Virtual Events
- Hybrid Events
- Event Management
- Live Streaming
- Video
- Acquired
---
