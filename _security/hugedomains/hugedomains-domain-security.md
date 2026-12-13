---
api_specs:
- filename: hugedomains-public-catalog-api-openapi.yml
  format: yaml
  label: HugeDomains Public Catalog API
  slug: hugedomains-public-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hugedomains/openapi/hugedomains-public-catalog-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-03'
    index:
    - alpn:
      - h2
      target: api.hugedomains.com
    published: true
  dnssec: false
  domain: hugedomains.com
  spf: true
hosts:
- cert_expires: Jan 15 15:09:36 2027 GMT
  host: www.hugedomains.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: HugeDomains Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HugeDomains, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: HugeDomains
provider_slug: hugedomains
slug: hugedomains-domain-security
source_filename: hugedomains-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hugedomains.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 15:09:36 2027 GMT\n  hsts: false\ndomains:\n- domain: hugedomains.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-03'\n    published: true\n    index:\n    - target: api.hugedomains.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/hugedomains/security/hugedomains-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Domain
- Marketplace
- E-Commerce
- DNS
- Branding
---
