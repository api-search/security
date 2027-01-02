---
api_specs:
- filename: balticfirms-eu-auth-api-openapi.yml
  format: yaml
  label: Baltic Firms Auth API
  slug: balticfirms-eu-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balticfirms-eu/openapi/balticfirms-eu-auth-api-openapi.yml
- filename: balticfirms-eu-companies-api-openapi.yml
  format: yaml
  label: Baltic Firms Companies API
  slug: balticfirms-eu-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balticfirms-eu/openapi/balticfirms-eu-companies-api-openapi.yml
- filename: balticfirms-eu-datasets-api-openapi.yml
  format: yaml
  label: Baltic Firms Datasets API
  slug: balticfirms-eu-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balticfirms-eu/openapi/balticfirms-eu-datasets-api-openapi.yml
- filename: balticfirms-eu-feeds-api-openapi.yml
  format: yaml
  label: Baltic Firms Feeds API
  slug: balticfirms-eu-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balticfirms-eu/openapi/balticfirms-eu-feeds-api-openapi.yml
- filename: balticfirms-eu-reviews-api-openapi.yml
  format: yaml
  label: Baltic Firms Reviews API
  slug: balticfirms-eu-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balticfirms-eu/openapi/balticfirms-eu-reviews-api-openapi.yml
- filename: balticfirms-eu-stats-api-openapi.yml
  format: yaml
  label: Baltic Firms Stats API
  slug: balticfirms-eu-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balticfirms-eu/openapi/balticfirms-eu-stats-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: balticfirms.eu
  spf: true
hosts:
- cert_expires: Feb 17 15:55:13 2027 GMT
  host: www.balticfirms.eu
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Baltic Firms Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Baltic Firms, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Baltic Firms
provider_slug: balticfirms-eu
slug: balticfirms-eu-domain-security
source_filename: balticfirms-eu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.balticfirms.eu\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 15:55:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: balticfirms.eu\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/balticfirms-eu/security/balticfirms-eu-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Data
- Baltic
- Registries
---
