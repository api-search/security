---
api_specs:
- filename: bunting-labs-layers-api-openapi.yml
  format: yaml
  label: Bunting Labs Layers API
  slug: bunting-labs-layers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bunting-labs/openapi/bunting-labs-layers-api-openapi.yml
- filename: bunting-labs-maps-api-openapi.yml
  format: yaml
  label: Bunting Labs Maps API
  slug: bunting-labs-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bunting-labs/openapi/bunting-labs-maps-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: buntinglabs.com
  spf: true
hosts:
- cert_expires: Jan 11 02:06:06 2027 GMT
  host: buntinglabs.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Bunting Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bunting Labs, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Bunting Labs
provider_slug: bunting-labs
slug: bunting-labs-domain-security
source_filename: bunting-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: buntinglabs.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 02:06:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: buntinglabs.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bunting-labs/security/bunting-labs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Biotechnology
- Laboratory Automation
- Artificial Intelligence
- Cloud APIs
---
