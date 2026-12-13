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
  domain: eversports.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: eversportsmanager.com
  spf: true
hosts:
- cert_expires: Feb 11 07:35:32 2027 GMT
  host: www.eversports.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 14 23:28:59 2027 GMT
  host: helpcenter.eversportsmanager.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 12 13:58:47 2027 GMT
  host: provider-api.eversportsmanager.io
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Eversports Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Eversports, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Eversports
provider_slug: eversports
slug: eversports-domain-security
source_filename: eversports-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.eversports.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 07:35:32 2027 GMT\n  hsts: false\n- host: helpcenter.eversportsmanager.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 23:28:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: provider-api.eversportsmanager.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 13:58:47 2027 GMT\n  hsts: null\ndomains:\n- domain: eversports.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n- domain: eversportsmanager.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/eversports/security/eversports-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Sports
- Fitness
- Booking
- Scheduling
- Wellness
- GraphQL
- Reservations
- Event
---
