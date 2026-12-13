---
api_specs:
- filename: whatfontis-openapi-generated.yml
  format: yaml
  label: WhatFontIS API
  slug: whatfontis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whatfontis/openapi/_ae-authored/whatfontis-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:webmaster@whatfontis.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: whatfontis.com
  spf: true
hosts:
- cert_expires: Feb 19 13:30:05 2027 GMT
  host: whatfontis.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 19 13:30:05 2027 GMT
  host: www.whatfontis.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: WhatFontIS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WhatFontIS, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: WhatFontIS
provider_slug: whatfontis
slug: whatfontis-domain-security
source_filename: whatfontis-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: whatfontis.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 13:30:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.whatfontis.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 13:30:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: whatfontis.com\n  dnssec: false\n  caa:\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:webmaster@whatfontis.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/whatfontis/security/whatfontis-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Font Identification
- Artificial Intelligence
- Design Tools
- Typography
---
