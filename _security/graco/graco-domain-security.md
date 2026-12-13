---
description: ''
domains:
- caa:
  - 0 issue "awstrust.com"
  - 0 issue "amazonaws.com"
  - 0 iodef "mailto:cybersecurity@graco.com"
  - 0 issue "digicert.com"
  - 0 issue "amazontrust.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: graco.com
  spf: true
hosts:
- cert_expires: Mar 23 23:59:59 2027 GMT
  host: www.graco.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  tls_version: TLSv1.3
- host: developer.graco.com
  https: false
- host: api.graco.com
  https: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Graco Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Graco, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Graco
provider_slug: graco
slug: graco-domain-security
source_filename: graco-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.graco.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 23 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: developer.graco.com\n  https: false\n- host: api.graco.com\n  https: false\ndomains:\n- domain: graco.com\n  dnssec: false\n  caa:\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 iodef \"mailto:cybersecurity@graco.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/graco/security/graco-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fluid Handling
- Manufacturing
- Industrial
- Equipment
- Automation
---
