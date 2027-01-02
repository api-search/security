---
description: ''
domains:
- caa:
  - 0 issuewild "digicert.com"
  - 0 issue "sectigo.com"
  - 0 issuewild "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:soc.alert@industowers.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: true
  domain: industowers.com
  spf: true
hosts:
- cert_expires: Jan 20 10:09:33 2027 GMT
  host: industowers.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Indus Towers Bom Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Indus Towers Bom, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Indus Towers Bom
provider_slug: indus-towers-bom
slug: indus-towers-bom-domain-security
source_filename: indus-towers-bom-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: industowers.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 10:09:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: industowers.com\n  dnssec: true\n  caa:\n  - 0 issuewild \"digicert.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:soc.alert@industowers.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/indus-towers-bom/security/indus-towers-bom-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Telecommunications
- Infrastructure
- India
- Towers
- Mobile
---
