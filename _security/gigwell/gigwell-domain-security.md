---
description: ''
domains:
- caa:
  - 0 issue "amazontrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "r3.o.lencr.org"
  - 0 issuewild "amazontrust.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: gigwell.com
  spf: true
hosts:
- cert_expires: Feb  2 04:23:45 2027 GMT
  host: www.gigwell.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Gigwell Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gigwell, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Gigwell
provider_slug: gigwell
slug: gigwell-domain-security
source_filename: gigwell-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gigwell.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 04:23:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: gigwell.com\n  dnssec: false\n  caa:\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"r3.o.lencr.org\"\n  - 0 issuewild \"amazontrust.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gigwell/security/gigwell-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Booking Management
- Live Entertainment
- Music Industry
- Talent Agencies
- Events
- Ticketing
---
