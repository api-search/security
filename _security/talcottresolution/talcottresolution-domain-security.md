---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: talcottresolution.com
  spf: true
hosts:
- cert_expires: Mar  6 17:27:15 2027 GMT
  host: talcottresolution.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Talcottresolution Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Talcottresolution, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Talcottresolution
provider_slug: talcottresolution
slug: talcottresolution-domain-security
source_filename: talcottresolution-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: talcottresolution.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  6 17:27:15 2027 GMT\n  hsts: false\ndomains:\n- domain: talcottresolution.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/talcottresolution/security/talcottresolution-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Company
- Placeholder
- Data
---
