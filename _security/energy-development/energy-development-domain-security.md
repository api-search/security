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
  domain: energy.com.ph
  spf: true
hosts:
- cert_expires: May 29 03:54:05 2027 GMT
  host: energy.com.ph
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Energy Development Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Energy Development, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Energy Development
provider_slug: energy-development
slug: energy-development-domain-security
source_filename: energy-development-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: energy.com.ph\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 03:54:05 2027 GMT\n  hsts: null\ndomains:\n- domain: energy.com.ph\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/energy-development/security/energy-development-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
