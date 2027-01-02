---
api_specs:
- filename: extractivio-com-conversions-api-openapi.yml
  format: yaml
  label: Extractivio Conversions API
  slug: extractivio-com-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extractivio-com/openapi/extractivio-com-conversions-api-openapi.yml
- filename: extractivio-com-convert-api-openapi.yml
  format: yaml
  label: Extractivio Convert API
  slug: extractivio-com-convert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extractivio-com/openapi/extractivio-com-convert-api-openapi.yml
- filename: extractivio-com-usage-api-openapi.yml
  format: yaml
  label: Extractivio Usage API
  slug: extractivio-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extractivio-com/openapi/extractivio-com-usage-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: extractivio.com
  spf: true
hosts:
- cert_expires: Feb 24 21:23:28 2027 GMT
  host: www.extractivio.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Extractivio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Extractivio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Extractivio
provider_slug: extractivio-com
slug: extractivio-com-domain-security
source_filename: extractivio-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.extractivio.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 21:23:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: extractivio.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/extractivio-com/security/extractivio-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Data Extraction
- Automation
- Banking
---
