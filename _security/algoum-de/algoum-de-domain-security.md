---
api_specs:
- filename: algoum-de-common-api-openapi.yml
  format: yaml
  label: Algoum Common API
  slug: algoum-de-common-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algoum-de/openapi/algoum-de-common-api-openapi.yml
- filename: algoum-de-events-api-openapi.yml
  format: yaml
  label: Algoum Events API
  slug: algoum-de-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algoum-de/openapi/algoum-de-events-api-openapi.yml
- filename: algoum-de-insider-api-openapi.yml
  format: yaml
  label: Algoum Insider API
  slug: algoum-de-insider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algoum-de/openapi/algoum-de-insider-api-openapi.yml
- filename: algoum-de-institutional-api-openapi.yml
  format: yaml
  label: Algoum Institutional API
  slug: algoum-de-institutional-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algoum-de/openapi/algoum-de-institutional-api-openapi.yml
- filename: algoum-de-ownership-api-openapi.yml
  format: yaml
  label: Algoum Ownership API
  slug: algoum-de-ownership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algoum-de/openapi/algoum-de-ownership-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: algoum.de
  spf: true
hosts:
- cert_expires: Mar  1 13:03:22 2027 GMT
  host: algoum.de
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  1 13:03:22 2027 GMT
  host: api.algoum.de
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Algoum Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Algoum, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Algoum
provider_slug: algoum-de
slug: algoum-de-domain-security
source_filename: algoum-de-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: algoum.de\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 13:03:22 2027 GMT\n  hsts: false\n- host: api.algoum.de\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 13:03:22 2027 GMT\n  hsts: false\ndomains:\n- domain: algoum.de\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/algoum-de/security/algoum-de-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Finance
- SEC
- Insider Trading
- Institutional Holdings
- Material Events
- Beneficial Ownership
---
