---
api_specs:
- filename: taxmeter-lt-agent-api-openapi.yml
  format: yaml
  label: Taxmeter Agent API
  slug: taxmeter-lt-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxmeter-lt/openapi/taxmeter-lt-agent-api-openapi.yml
- filename: taxmeter-lt-upload-api-openapi.yml
  format: yaml
  label: Taxmeter Upload API
  slug: taxmeter-lt-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxmeter-lt/openapi/taxmeter-lt-upload-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: taxmeter.lt
  spf: true
hosts:
- cert_expires: Jan  5 11:05:21 2027 GMT
  host: taxmeter.lt
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Taxmeter Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Taxmeter, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Taxmeter
provider_slug: taxmeter-lt
slug: taxmeter-lt-domain-security
source_filename: taxmeter-lt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: taxmeter.lt\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 11:05:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: taxmeter.lt\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/taxmeter-lt/security/taxmeter-lt-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Accounting
- Artificial Intelligence
- Bookkeeping
- VAT
- Lithuania
---
