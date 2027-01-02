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
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: proxmint.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 26 17:39:38 2027 GMT
  host: proxmint.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Proxmint Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Proxmint, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Proxmint
provider_slug: proxmint
slug: proxmint-domain-security
source_filename: proxmint-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: proxmint.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 17:39:38 2027 GMT\n  hsts: null\ndomains:\n- domain: proxmint.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/proxmint/security/proxmint-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Proxy
- Web Scraping
- Billing
- Geo-Targeting
---
