---
api_specs:
- filename: neckrez-tech-catalogue-api-openapi.yml
  format: yaml
  label: Neckrez Catalogue API
  slug: neckrez-tech-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neckrez-tech/openapi/neckrez-tech-catalogue-api-openapi.yml
- filename: neckrez-tech-public-api-api-openapi.yml
  format: yaml
  label: Neckrez Public API
  slug: neckrez-tech-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neckrez-tech/openapi/neckrez-tech-public-api-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: neckrez.tech
  spf: true
hosts:
- cert_expires: Feb 10 20:31:04 2027 GMT
  host: neckrez.tech
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Neckrez Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Neckrez, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Neckrez
provider_slug: neckrez-tech
slug: neckrez-tech-domain-security
source_filename: neckrez-tech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: neckrez.tech\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 20:31:04 2027 GMT\n  hsts: false\ndomains:\n- domain: neckrez.tech\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/neckrez-tech/security/neckrez-tech-domain-security.yml
summary_line: TLSv1.3
tags:
- Hosting
- VPS
- Crypto Payments
- Cloud
---
