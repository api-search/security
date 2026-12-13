---
api_specs:
- filename: dennery-api-openapi.json
  format: json
  label: AgentNative Data Exchange Api API
  slug: agentnative-data-exchange-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dennery/openapi/_original/dennery-api-openapi.json
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: dennery.ai
  spf: true
hosts:
- cert_expires: Feb 16 20:05:19 2027 GMT
  host: agentnative.dennery.ai
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AgentNative Data Exchange (Dennery / Cazimedia, LLC) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AgentNative Data Exchange (Dennery / Cazimedia, LLC), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: AgentNative Data Exchange (Dennery / Cazimedia, LLC)
provider_slug: dennery
slug: dennery-domain-security
source_filename: dennery-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agentnative.dennery.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 20:05:19 2027 GMT\n  hsts: null\ndomains:\n- domain: dennery.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dennery/security/dennery-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Government Data
- Datasets
- Data Query
---
