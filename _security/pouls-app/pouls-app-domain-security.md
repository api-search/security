---
api_specs:
- filename: pouls-app-polls-json-api-openapi.yml
  format: yaml
  label: Pouls Polls.json API
  slug: pouls-app-polls-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pouls-app/openapi/pouls-app-polls-json-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: pouls.app
  spf: true
hosts:
- cert_expires: Feb 16 08:42:43 2027 GMT
  host: pouls.app
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pouls Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pouls, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Pouls
provider_slug: pouls-app
slug: pouls-app-domain-security
source_filename: pouls-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pouls.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 08:42:43 2027 GMT\n  hsts: false\ndomains:\n- domain: pouls.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pouls-app/security/pouls-app-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Polling
- French
- Elections
- Data
---
