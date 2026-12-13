---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: schemas.pub
  spf: false
hosts:
- cert_expires: Mar  5 02:06:58 2027 GMT
  host: schemas.pub
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Schemas.Pub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Schemas.Pub, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Schemas.Pub
provider_slug: schemas-pub
slug: schemas-pub-domain-security
source_filename: schemas-pub-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: schemas.pub\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 02:06:58 2027 GMT\n  hsts: false\ndomains:\n- domain: schemas.pub\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/schemas-pub/security/schemas-pub-domain-security.yml
summary_line: TLSv1.3
tags:
- Schema
- JSON Schema
- Schema Registry
- Data Portability
- Interoperability
- Data Standards
- MCP
- Persistent Identifiers
---
