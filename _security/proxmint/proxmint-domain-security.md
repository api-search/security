---
api_specs:
- filename: proxmint-customer-api-api-openapi.yml
  format: yaml
  label: Proxmint Customer API
  slug: proxmint-customer-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxmint/openapi/proxmint-customer-api-api-openapi.yml
- filename: proxmint-free-proxies-api-openapi.yml
  format: yaml
  label: Proxmint Free proxies API
  slug: proxmint-free-proxies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxmint/openapi/proxmint-free-proxies-api-openapi.yml
- filename: proxmint-geolocation-api-openapi.yml
  format: yaml
  label: Proxmint Geolocation API
  slug: proxmint-geolocation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxmint/openapi/proxmint-geolocation-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: proxmint.com
  spf: true
hosts:
- cert_expires: Jan 26 17:39:38 2027 GMT
  host: proxmint.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Proxmint Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Proxmint, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Proxmint
provider_slug: proxmint
slug: proxmint-domain-security
source_filename: proxmint-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: proxmint.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 17:39:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: proxmint.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/proxmint/security/proxmint-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Proxy
- Web Scraping
- Billing
- Geo-Targeting
---
