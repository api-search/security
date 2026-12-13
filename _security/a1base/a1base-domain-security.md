---
api_specs:
- filename: a1base-openapi-generated.yml
  format: yaml
  label: A1Base API
  slug: a1base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a1base/openapi/_ae-authored/a1base-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: true
  domain: a1base.com
  spf: false
hosts:
- cert_expires: Feb 25 12:30:42 2027 GMT
  host: www.a1base.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: A1Base Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for A1Base, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=none).'
provider_name: A1Base
provider_slug: a1base
slug: a1base-domain-security
source_filename: a1base-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.a1base.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 12:30:42 2027 GMT\n  hsts: false\ndomains:\n- domain: a1base.com\n  dnssec: true\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/a1base/security/a1base-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Social Network
- Consumer Tech
- Platform
---
