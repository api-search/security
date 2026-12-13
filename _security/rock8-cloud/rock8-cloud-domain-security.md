---
api_specs:
- filename: rock8-cloud-openapi-generated.yml
  format: yaml
  label: Rock8Cloud API
  slug: rock8-cloud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rock8-cloud/openapi/_ae-authored/rock8-cloud-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: rock8.cloud
  spf: true
hosts:
- cert_expires: Dec 29 11:39:20 2026 GMT
  host: rock8.cloud
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Rock8Cloud Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rock8Cloud, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Rock8Cloud
provider_slug: rock8-cloud
slug: rock8-cloud-domain-security
source_filename: rock8-cloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rock8.cloud\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 29 11:39:20 2026 GMT\n  hsts: false\ndomains:\n- domain: rock8.cloud\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rock8-cloud/security/rock8-cloud-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- AI-native
- Cloud Platform
- Deployment
- Code Review
---
