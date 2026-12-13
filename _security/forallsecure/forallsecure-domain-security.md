---
api_specs:
- filename: forallsecure-openapi-generated.yml
  format: yaml
  label: ForAllSecure API
  slug: forallsecure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forallsecure/openapi/_ae-authored/forallsecure-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: mayhem.security
  spf: true
hosts:
- cert_expires: Jan 25 12:15:55 2027 GMT
  host: mayhem.security
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ForAllSecure Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ForAllSecure, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ForAllSecure
provider_slug: forallsecure
slug: forallsecure-domain-security
source_filename: forallsecure-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mayhem.security\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 12:15:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: mayhem.security\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/forallsecure/security/forallsecure-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Security
- API Testing
- Artificial Intelligence
- Automation
- Enterprise
---
