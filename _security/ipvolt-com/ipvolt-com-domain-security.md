---
api_specs:
- filename: ipvolt-com-beta-api-openapi.yml
  format: yaml
  label: ipvolt Beta API
  slug: ipvolt-com-beta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipvolt-com/openapi/ipvolt-com-beta-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-06'
    index:
    - alpn:
      - h3
      - h2
      target: ipvolt.com
    published: true
  dnssec: true
  domain: ipvolt.com
  spf: true
hosts:
- cert_expires: Feb 12 13:39:06 2027 GMT
  host: ipvolt.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 10 15:21:40 2027 GMT
  host: mcp.ipvolt.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ipvolt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ipvolt, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: ipvolt
provider_slug: ipvolt-com
slug: ipvolt-com-domain-security
source_filename: ipvolt-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ipvolt.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 13:39:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.ipvolt.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 15:21:40 2027 GMT\n  hsts: null\ndomains:\n- domain: ipvolt.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-06'\n    published: true\n    index:\n    - target: ipvolt.com\n      alpn:\n      - h3\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/ipvolt-com/security/ipvolt-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Proxy
- Developer Tools
- Infrastructure
- Networking
- Data
---
