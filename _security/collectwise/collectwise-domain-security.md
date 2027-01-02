---
api_specs:
- filename: collectwise-openapi-generated.yml
  format: yaml
  label: CollectWise API
  slug: collectwise-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/collectwise/openapi/_ae-authored/collectwise-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: collectwise.com
  spf: true
hosts:
- cert_expires: Jan 23 06:02:41 2027 GMT
  host: collectwise.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CollectWise Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CollectWise, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CollectWise
provider_slug: collectwise
slug: collectwise-domain-security
source_filename: collectwise-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: collectwise.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 06:02:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: collectwise.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/collectwise/security/collectwise-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Artificial Intelligence
- Debt Collection
- Automation
- Software-as-a-Service
---
