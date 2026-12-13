---
api_specs:
- filename: dework-openapi-generated.yml
  format: yaml
  label: Dework API
  slug: dework-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dework/openapi/_ae-authored/dework-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: dework.xyz
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: gitbook.io
  spf: true
hosts:
- cert_expires: Mar  7 19:17:05 2027 GMT
  host: dework.xyz
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 10 23:38:38 2027 GMT
  host: dework.gitbook.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 17 22:58:10 2027 GMT
  host: api.dework.xyz
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Dework Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dework, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Dework
provider_slug: dework
slug: dework-domain-security
source_filename: dework-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dework.xyz\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 19:17:05 2027 GMT\n  hsts: false\n- host: dework.gitbook.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:38:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.dework.xyz\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 22:58:10 2027 GMT\n  hsts: null\ndomains:\n- domain: dework.xyz\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n- domain: gitbook.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dework/security/dework-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Crypto Tools
- Web3
- DAO
- Task Management
- Bounties
- Project Management
- Decentralized Work
---
