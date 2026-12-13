---
api_specs:
- filename: hydracept-com-public-api-api-openapi.yml
  format: yaml
  label: hydracept-com Public API
  slug: hydracept-com-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hydracept-com/openapi/hydracept-com-public-api-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dnssec: false
  domain: hydracept.com
  spf: true
hosts:
- cert_expires: Jan  6 11:43:29 2027 GMT
  host: hydracept.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: hydracept-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for hydracept-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: hydracept-com
provider_slug: hydracept-com
slug: hydracept-com-domain-security
source_filename: hydracept-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-10-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hydracept.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  6 11:43:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: hydracept.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n"
source_yaml_url: https://artifacts.apis.io/hydracept-com/security/hydracept-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- External Capabilities
- Durable Jobs
- Billing
---
