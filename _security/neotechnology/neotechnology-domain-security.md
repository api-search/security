---
api_specs:
- filename: neotechnology-openapi-generated.yml
  format: yaml
  label: Neotechnology API
  slug: neotechnology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neotechnology/openapi/_ae-authored/neotechnology-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue ";"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-16'
    index:
    - alpn:
      - h2
      - h3
      target: neo4j.com
    published: true
  dnssec: true
  domain: neo4j.com
  spf: true
hosts:
- cert_expires: Mar  6 20:08:41 2027 GMT
  host: neo4j.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Neotechnology Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Neotechnology, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Neotechnology
provider_slug: neotechnology
slug: neotechnology-domain-security
source_filename: neotechnology-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: neo4j.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 20:08:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: neo4j.com\n  dnssec: true\n  caa:\n  - 0 issue \";\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-16'\n    published: true\n    index:\n    - target: neo4j.com\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/neotechnology/security/neotechnology-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Graph Database
- Data Intelligence
- Artificial Intelligence
- Enterprise
- Knowledge Graph
---
