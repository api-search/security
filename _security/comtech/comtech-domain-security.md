---
description: ''
domains:
- caa:
  - 0 issue "ssl.com"
  - 0 issue "digicert.com"
  - 0 iodef "mailto:corpsoftwaremanager@comtech.com"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: comtech.com
  spf: true
hosts:
- cert_expires: Jan  6 13:54:02 2027 GMT
  host: comtech.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Comtech Telecommunications Corp. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Comtech Telecommunications Corp., probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Comtech Telecommunications Corp.
provider_slug: comtech
slug: comtech-domain-security
source_filename: comtech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: comtech.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  6 13:54:02 2027 GMT\n  hsts: false\ndomains:\n- domain: comtech.com\n  dnssec: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issue \"digicert.com\"\n  - 0 iodef \"mailto:corpsoftwaremanager@comtech.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/comtech/security/comtech-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Satellite
- Public Safety
- Defense
- Enterprise
- Telecommunications
---
