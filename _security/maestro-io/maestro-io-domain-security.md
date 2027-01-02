---
api_specs:
- filename: maestro-io-openapi-generated.yml
  format: yaml
  label: Maestro API
  slug: maestro-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maestro-io/openapi/_ae-authored/maestro-io-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: maestro.io
  spf: true
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: true
  domain: maestroio.com
  spf: false
hosts:
- cert_expires: Feb 25 04:13:41 2027 GMT
  host: www.maestro.io
  hsts: true
  hsts_max_age: 31557600
  https: true
  tls_version: TLSv1.2
- cert_expires: Mar 12 07:03:01 2027 GMT
  host: maestroio.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Maestro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Maestro, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Maestro
provider_slug: maestro-io
slug: maestro-io-domain-security
source_filename: maestro-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.maestro.io\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 25 04:13:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: maestroio.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 07:03:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: maestro.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n- domain: maestroio.com\n  dnssec: true\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/maestro-io/security/maestro-io-domain-security.yml
summary_line: TLSv1.2 · HSTS · DNSSEC · DMARC
tags:
- Interactive Video
- Direct to Consumer
- Video Analytics
- Audience Engagement
---
