---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: onedyas.com
  spf: true
hosts:
- cert_expires: Feb 24 12:07:43 2027 GMT
  host: onedyas.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ONE-Dyas B.V. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ONE-Dyas B.V., probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ONE-Dyas B.V.
provider_slug: onedyas
slug: onedyas-domain-security
source_filename: onedyas-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: onedyas.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 12:07:43 2027 GMT\n  hsts: false\ndomains:\n- domain: onedyas.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/onedyas/security/onedyas-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Energy
- Oil and Gas
- Exploration
- Production
- Netherlands
- Company
---
