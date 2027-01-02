---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: immunocore.com
  spf: true
hosts:
- cert_expires: Jan 20 08:07:16 2027 GMT
  host: immunocore.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Immunocore Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Immunocore, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Immunocore
provider_slug: immunocore
slug: immunocore-domain-security
source_filename: immunocore-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: immunocore.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 08:07:16 2027 GMT\n  hsts: null\ndomains:\n- domain: immunocore.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/immunocore/security/immunocore-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
