---
api_specs:
- filename: vepathos-com-deliveries-api-openapi.yml
  format: yaml
  label: Vepathos Deliveries API
  slug: vepathos-com-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vepathos-com/openapi/vepathos-com-deliveries-api-openapi.yml
- filename: vepathos-com-drivers-api-openapi.yml
  format: yaml
  label: Vepathos Drivers API
  slug: vepathos-com-drivers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vepathos-com/openapi/vepathos-com-drivers-api-openapi.yml
- filename: vepathos-com-fleets-api-openapi.yml
  format: yaml
  label: Vepathos Fleets API
  slug: vepathos-com-fleets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vepathos-com/openapi/vepathos-com-fleets-api-openapi.yml
- filename: vepathos-com-lots-api-openapi.yml
  format: yaml
  label: Vepathos Lots API
  slug: vepathos-com-lots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vepathos-com/openapi/vepathos-com-lots-api-openapi.yml
- filename: vepathos-com-milestones-api-openapi.yml
  format: yaml
  label: Vepathos Milestones API
  slug: vepathos-com-milestones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vepathos-com/openapi/vepathos-com-milestones-api-openapi.yml
- filename: vepathos-com-templates-api-openapi.yml
  format: yaml
  label: Vepathos Templates API
  slug: vepathos-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vepathos-com/openapi/vepathos-com-templates-api-openapi.yml
- filename: vepathos-com-vehicles-api-openapi.yml
  format: yaml
  label: Vepathos Vehicles API
  slug: vepathos-com-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vepathos-com/openapi/vepathos-com-vehicles-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: vepathos.com
  spf: true
hosts:
- cert_expires: Feb  3 01:36:31 2027 GMT
  host: vepathos.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vepathos Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vepathos, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Vepathos
provider_slug: vepathos-com
slug: vepathos-com-domain-security
source_filename: vepathos-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vepathos.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 01:36:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: vepathos.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vepathos-com/security/vepathos-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Logistics
- Route Optimization
- Delivery
- Software-as-a-Service
---
