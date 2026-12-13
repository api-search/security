---
api_specs:
- filename: ugc-africa-openapi-generated.yml
  format: yaml
  label: UGC API
  slug: ugc-africa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ugc-africa/openapi/_ae-authored/ugc-africa-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: ugc.africa
  spf: true
hosts:
- cert_expires: Feb 11 13:08:08 2027 GMT
  host: ugc.africa
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: UGC Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UGC, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: UGC
provider_slug: ugc-africa
slug: ugc-africa-domain-security
source_filename: ugc-africa-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ugc.africa\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 13:08:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: ugc.africa\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ugc-africa/security/ugc-africa-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Advertising
- Creator Economy
- Performance Marketing
- API Platform
- Africa
- Company
---
