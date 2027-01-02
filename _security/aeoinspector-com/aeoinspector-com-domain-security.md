---
api_specs:
- filename: aeoinspector-com-openapi.yml
  format: yaml
  label: AEO Inspector API
  slug: aeo-inspector-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aeoinspector-com/openapi/aeoinspector-com-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: false
  domain: aeoinspector.com
  spf: true
hosts:
- cert_expires: Feb 15 00:57:25 2027 GMT
  host: aeoinspector.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AEO Inspector Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AEO Inspector, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: AEO Inspector
provider_slug: aeoinspector-com
slug: aeoinspector-com-domain-security
source_filename: aeoinspector-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aeoinspector.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 00:57:25 2027 GMT\n  hsts: false\ndomains:\n- domain: aeoinspector.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aeoinspector-com/security/aeoinspector-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- AI crawler optimization
- Answer Engine Optimization
- SEO
- Agent‑Ready Checks
- Structured Data
---
