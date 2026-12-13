---
api_specs:
- filename: deepcure-openapi-generated.yml
  format: yaml
  label: DeepCure API
  slug: deepcure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepcure/openapi/_ae-authored/deepcure-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: deepcure.com
  spf: true
hosts:
- cert_expires: Feb  6 18:51:44 2027 GMT
  host: deepcure.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: DeepCure Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DeepCure, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: DeepCure
provider_slug: deepcure
slug: deepcure-domain-security
source_filename: deepcure-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: deepcure.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 18:51:44 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: deepcure.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/deepcure/security/deepcure-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Biotechnology
- Artificial Intelligence
- Drug Discovery
- Immunology
- Healthcare
---
