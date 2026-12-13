---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: true
  domain: swatgenx.com
  spf: true
hosts:
- cert_expires: Jan  5 15:02:28 2027 GMT
  host: swatgenx.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SWATGenX Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SWATGenX, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: SWATGenX
provider_slug: swatgenx-com
slug: swatgenx-com-domain-security
source_filename: swatgenx-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: swatgenx.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 15:02:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: swatgenx.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/swatgenx-com/security/swatgenx-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Watershed
- Modeling
- SWAT+
- Groundwater
---
