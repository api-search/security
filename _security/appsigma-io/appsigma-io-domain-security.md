---
api_specs:
- filename: appsigma-io-applications-api-openapi.yml
  format: yaml
  label: AppSigma Applications API
  slug: appsigma-io-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appsigma-io/openapi/appsigma-io-applications-api-openapi.yml
- filename: appsigma-io-charts-api-openapi.yml
  format: yaml
  label: AppSigma Charts API
  slug: appsigma-io-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appsigma-io/openapi/appsigma-io-charts-api-openapi.yml
- filename: appsigma-io-developers-api-openapi.yml
  format: yaml
  label: AppSigma Developers API
  slug: appsigma-io-developers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appsigma-io/openapi/appsigma-io-developers-api-openapi.yml
- filename: appsigma-io-editorialitems-api-openapi.yml
  format: yaml
  label: AppSigma Editorial Items API
  slug: appsigma-io-editorialitems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appsigma-io/openapi/appsigma-io-editorialitems-api-openapi.yml
- filename: appsigma-io-events-api-openapi.yml
  format: yaml
  label: AppSigma Events API
  slug: appsigma-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appsigma-io/openapi/appsigma-io-events-api-openapi.yml
- filename: appsigma-io-search-api-openapi.yml
  format: yaml
  label: AppSigma Search API
  slug: appsigma-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appsigma-io/openapi/appsigma-io-search-api-openapi.yml
- filename: appsigma-io-usage-api-openapi.yml
  format: yaml
  label: AppSigma Usage API
  slug: appsigma-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appsigma-io/openapi/appsigma-io-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: appsigma.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
hosts:
- cert_expires: Feb 16 20:30:38 2027 GMT
  host: appsigma.io
  hsts: false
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
name: AppSigma Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AppSigma, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: AppSigma
provider_slug: appsigma-io
slug: appsigma-io-domain-security
source_filename: appsigma-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: appsigma.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 20:30:38 2027 GMT\n  hsts: false\ndomains:\n- domain: appsigma.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/appsigma-io/security/appsigma-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- ASO
- App Store Analytics
- Keyword Tracking
- Review Insights
- Chart Tracking
- AI Agents
---
