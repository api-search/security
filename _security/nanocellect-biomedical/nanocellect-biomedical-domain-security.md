---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: nanocellect.com
  spf: true
hosts:
- cert_expires: Feb 12 00:08:32 2027 GMT
  host: nanocellect.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: NanoCellect Biomedical Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NanoCellect Biomedical, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: NanoCellect Biomedical
provider_slug: nanocellect-biomedical
slug: nanocellect-biomedical-domain-security
source_filename: nanocellect-biomedical-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nanocellect.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 00:08:32 2027 GMT\n  hsts: false\ndomains:\n- domain: nanocellect.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nanocellect-biomedical/security/nanocellect-biomedical-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Biotechnology
- Cell Sorting
- Single Cell Analysis
- Research Tools
---
