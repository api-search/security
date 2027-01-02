---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: concordmaterials.com
  spf: true
hosts:
- cert_expires: Mar 13 12:16:28 2027 GMT
  host: concordmaterials.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Concord Materials Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Concord Materials, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Concord Materials
provider_slug: concord-materials
slug: concord-materials-domain-security
source_filename: concord-materials-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: concordmaterials.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 12:16:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: concordmaterials.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/concord-materials/security/concord-materials-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
