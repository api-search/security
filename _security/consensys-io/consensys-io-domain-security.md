---
api_specs:
- filename: consensys-io-openapi-generated.yml
  format: yaml
  label: ConsenSys API
  slug: consensys-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/consensys-io/openapi/_ae-authored/consensys-io-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: true
  domain: consensys.com
  spf: true
hosts:
- cert_expires: Feb 25 06:11:28 2027 GMT
  host: consensys.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ConsenSys Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ConsenSys, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: ConsenSys
provider_slug: consensys-io
slug: consensys-io-domain-security
source_filename: consensys-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: consensys.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 06:11:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: consensys.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/consensys-io/security/consensys-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Blockchain
- Infrastructure
- Developer Tools
- Enterprise
- ConsenSys
---
