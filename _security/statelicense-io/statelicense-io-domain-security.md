---
api_specs:
- filename: statelicense-io-api-openapi.json
  format: json
  label: StateLicense API API
  slug: statelicense-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statelicense-io/openapi/_original/statelicense-io-api-openapi.json
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: statelicense.io
  spf: true
hosts:
- cert_expires: Jan  2 04:49:54 2027 GMT
  host: statelicense.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: StateLicense Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for StateLicense, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: StateLicense
provider_slug: statelicense-io
slug: statelicense-io-domain-security
source_filename: statelicense-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: statelicense.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  2 04:49:54 2027 GMT\n  hsts: false\ndomains:\n- domain: statelicense.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/statelicense-io/security/statelicense-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Contractor
- License
- Data
---
