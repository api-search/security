---
api_specs:
- filename: senzing-com-openapi-generated.yml
  format: yaml
  label: Senzing API
  slug: senzing-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senzing-com/openapi/_ae-authored/senzing-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: true
  domain: senzing.com
  spf: true
hosts:
- cert_expires: Dec 30 08:07:08 2026 GMT
  host: senzing.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Senzing Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Senzing, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Senzing
provider_slug: senzing-com
slug: senzing-com-domain-security
source_filename: senzing-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: senzing.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 30 08:07:08 2026 GMT\n  hsts: false\ndomains:\n- domain: senzing.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/senzing-com/security/senzing-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Entity Resolution
- Artificial Intelligence
- Data Quality
- Fraud Prevention
---
