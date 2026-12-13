---
api_specs:
- filename: stalkchain-com-openapi.yml
  format: yaml
  label: StalkChain Data API
  slug: stalkchain-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: true
  domain: stalkchain.com
  spf: false
hosts:
- cert_expires: Jan 23 22:15:51 2027 GMT
  host: stalkchain.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 21 19:49:36 2027 GMT
  host: data.stalkchain.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: StalkChain Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for StalkChain, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=quarantine).'
provider_name: StalkChain
provider_slug: stalkchain-com
slug: stalkchain-com-domain-security
source_filename: stalkchain-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stalkchain.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 22:15:51 2027 GMT\n  hsts: false\n- host: data.stalkchain.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 19:49:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: stalkchain.com\n  dnssec: true\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stalkchain-com/security/stalkchain-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Cryptocurrency
- Data
- Artificial Intelligence
- Blockchain
- Analytics
---
