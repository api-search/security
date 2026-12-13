---
api_specs:
- filename: sourcelibrary-org-openapi-generated.yml
  format: yaml
  label: Source Library API
  slug: sourcelibrary-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcelibrary-org/openapi/_ae-authored/sourcelibrary-org-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: sourcelibrary.org
  spf: true
hosts:
- cert_expires: Feb  5 20:10:24 2027 GMT
  host: sourcelibrary.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Source Library Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Source Library, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Source Library
provider_slug: sourcelibrary-org
slug: sourcelibrary-org-domain-security
source_filename: sourcelibrary-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sourcelibrary.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 20:10:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sourcelibrary.org\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sourcelibrary-org/security/sourcelibrary-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Library
- Ancient Texts
- Translation
- Open Data
---
