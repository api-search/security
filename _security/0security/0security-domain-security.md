---
api_specs:
- filename: 0security-openapi-generated.yml
  format: yaml
  label: 0security API
  slug: 0security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/0security/openapi/_ae-authored/0security-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: 0.security
  spf: true
hosts:
- cert_expires: Mar  5 00:03:01 2027 GMT
  host: 0.security
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: 0security Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 0security, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: 0security
provider_slug: 0security
slug: 0security-domain-security
source_filename: 0security-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 0.security\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 00:03:01 2027 GMT\n  hsts: false\ndomains:\n- domain: 0.security\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/0security/security/0security-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Security
- Artificial Intelligence
- Open Source
- DevOps
- Vulnerability Management
---
