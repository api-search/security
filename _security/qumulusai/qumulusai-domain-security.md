---
api_specs:
- filename: qumulusai-jobs-api-openapi.yml
  format: yaml
  label: Qumulusai Jobs API
  slug: qumulusai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qumulusai/openapi/qumulusai-jobs-api-openapi.yml
- filename: qumulusai-servers-api-openapi.yml
  format: yaml
  label: Qumulusai Servers API
  slug: qumulusai-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qumulusai/openapi/qumulusai-servers-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: qumulusai.com
  spf: true
hosts:
- cert_expires: Jan 23 01:14:46 2027 GMT
  host: qumulusai.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Qumulusai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Qumulusai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Qumulusai
provider_slug: qumulusai
slug: qumulusai-domain-security
source_filename: qumulusai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: qumulusai.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 01:14:46 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: qumulusai.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qumulusai/security/qumulusai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Cloud
- GPU
- Infrastructure
---
