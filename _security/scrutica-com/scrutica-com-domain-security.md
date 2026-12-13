---
api_specs:
- filename: scrutica-com-datasets-api-openapi.yml
  format: yaml
  label: Scrutica Datasets API
  slug: scrutica-com-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrutica-com/openapi/scrutica-com-datasets-api-openapi.yml
- filename: scrutica-com-export-controls-api-openapi.yml
  format: yaml
  label: Scrutica Export Controls API
  slug: scrutica-com-export-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrutica-com/openapi/scrutica-com-export-controls-api-openapi.yml
- filename: scrutica-com-health-api-openapi.yml
  format: yaml
  label: Scrutica Health API
  slug: scrutica-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrutica-com/openapi/scrutica-com-health-api-openapi.yml
- filename: scrutica-com-page-md-api-openapi.yml
  format: yaml
  label: Scrutica Page Md API
  slug: scrutica-com-page-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrutica-com/openapi/scrutica-com-page-md-api-openapi.yml
- filename: scrutica-com-sovereign-programs-api-openapi.yml
  format: yaml
  label: Scrutica Sovereign Programs API
  slug: scrutica-com-sovereign-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrutica-com/openapi/scrutica-com-sovereign-programs-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: scrutica.com
  spf: true
hosts:
- cert_expires: Dec 30 16:07:34 2026 GMT
  host: scrutica.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Scrutica Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Scrutica, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Scrutica
provider_slug: scrutica-com
slug: scrutica-com-domain-security
source_filename: scrutica-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scrutica.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 30 16:07:34 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: scrutica.com\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scrutica-com/security/scrutica-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Compute
- Governance
- Infrastructure
- Data
---
