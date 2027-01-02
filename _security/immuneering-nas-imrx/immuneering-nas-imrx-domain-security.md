---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: immuneering.com
  spf: true
hosts:
- cert_expires: Jan 13 20:34:34 2027 GMT
  host: immuneering.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Immuneering Corporation Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Immuneering Corporation, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Immuneering Corporation
provider_slug: immuneering-nas-imrx
slug: immuneering-nas-imrx-domain-security
source_filename: immuneering-nas-imrx-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: immuneering.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 20:34:34 2027 GMT\n  hsts: false\ndomains:\n- domain: immuneering.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/immuneering-nas-imrx/security/immuneering-nas-imrx-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Oncology
- Biotechnology
- Cancer Therapeutics
- Deep Cyclic Inhibitors
---
