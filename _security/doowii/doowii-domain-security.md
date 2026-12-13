---
api_specs:
- filename: doowii-openapi-generated.yml
  format: yaml
  label: Doowii API
  slug: doowii-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doowii/openapi/_ae-authored/doowii-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: true
  domain: doowii.io
  spf: true
hosts:
- cert_expires: Feb 28 10:02:52 2027 GMT
  host: www.doowii.io
  hsts: true
  hsts_max_age: 31556926
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Doowii Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Doowii, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Doowii
provider_slug: doowii
slug: doowii-domain-security
source_filename: doowii-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.doowii.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 10:02:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: doowii.io\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/doowii/security/doowii-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Education
- Data Platform
- Analytics
- Artificial Intelligence
- K-12
---
