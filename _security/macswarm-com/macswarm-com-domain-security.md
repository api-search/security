---
api_specs:
- filename: macswarm-com-openapi-generated.yml
  format: yaml
  label: Macswarm API
  slug: macswarm-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macswarm-com/openapi/_ae-authored/macswarm-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: macswarm.com
  spf: true
hosts:
- cert_expires: Feb  5 16:32:30 2027 GMT
  host: macswarm.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Macswarm Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Macswarm, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Macswarm
provider_slug: macswarm-com
slug: macswarm-com-domain-security
source_filename: macswarm-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: macswarm.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 16:32:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: macswarm.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/macswarm-com/security/macswarm-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cloud
- macOS
- Artificial Intelligence
- Coding Agents
- Software-as-a-Service
---
