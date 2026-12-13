---
api_specs:
- filename: vuntum-com-claims-api-openapi.yml
  format: yaml
  label: Vuntum Claims API
  slug: vuntum-com-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vuntum-com/openapi/vuntum-com-claims-api-openapi.yml
- filename: vuntum-com-discovery-api-openapi.yml
  format: yaml
  label: Vuntum Discovery API
  slug: vuntum-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vuntum-com/openapi/vuntum-com-discovery-api-openapi.yml
- filename: vuntum-com-manufacturers-api-openapi.yml
  format: yaml
  label: Vuntum Manufacturers API
  slug: vuntum-com-manufacturers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vuntum-com/openapi/vuntum-com-manufacturers-api-openapi.yml
- filename: vuntum-com-market-api-openapi.yml
  format: yaml
  label: Vuntum Market API
  slug: vuntum-com-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vuntum-com/openapi/vuntum-com-market-api-openapi.yml
- filename: vuntum-com-robots-api-openapi.yml
  format: yaml
  label: Vuntum Robots API
  slug: vuntum-com-robots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vuntum-com/openapi/vuntum-com-robots-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: true
  domain: vuntum.com
  spf: true
hosts:
- cert_expires: Feb 24 23:55:38 2027 GMT
  host: vuntum.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vuntum Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vuntum, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Vuntum
provider_slug: vuntum-com
slug: vuntum-com-domain-security
source_filename: vuntum-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vuntum.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:55:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: vuntum.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vuntum-com/security/vuntum-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Robotics
- Humanoid Robots
- Data Platform
- OpenAPI
---
