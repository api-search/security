---
api_specs:
- filename: ploi-cloud-openapi-generated.yml
  format: yaml
  label: Ploi Cloud API
  slug: ploi-cloud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ploi-cloud/openapi/_ae-authored/ploi-cloud-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: true
  domain: ploi.cloud
  spf: true
hosts:
- cert_expires: Feb  8 07:04:57 2027 GMT
  host: ploi.cloud
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ploi Cloud Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ploi Cloud, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Ploi Cloud
provider_slug: ploi-cloud
slug: ploi-cloud-domain-security
source_filename: ploi-cloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ploi.cloud\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 07:04:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ploi.cloud\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ploi-cloud/security/ploi-cloud-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Cloud
- Hosting
- GDPR
- European
- Developers
---
