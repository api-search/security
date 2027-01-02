---
api_specs:
- filename: pagerender-io-cache-api-openapi.yml
  format: yaml
  label: Pagerender Cache API
  slug: pagerender-io-cache-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagerender-io/openapi/pagerender-io-cache-api-openapi.yml
- filename: pagerender-io-integrations-api-openapi.yml
  format: yaml
  label: Pagerender Integrations API
  slug: pagerender-io-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagerender-io/openapi/pagerender-io-integrations-api-openapi.yml
- filename: pagerender-io-public-api-openapi.yml
  format: yaml
  label: Pagerender Public API
  slug: pagerender-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagerender-io/openapi/pagerender-io-public-api-openapi.yml
- filename: pagerender-io-render-api-openapi.yml
  format: yaml
  label: Pagerender Render API
  slug: pagerender-io-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagerender-io/openapi/pagerender-io-render-api-openapi.yml
- filename: pagerender-io-reporting-api-openapi.yml
  format: yaml
  label: Pagerender Reporting API
  slug: pagerender-io-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagerender-io/openapi/pagerender-io-reporting-api-openapi.yml
- filename: pagerender-io-service-api-openapi.yml
  format: yaml
  label: Pagerender Service API
  slug: pagerender-io-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagerender-io/openapi/pagerender-io-service-api-openapi.yml
- filename: pagerender-io-tools-api-openapi.yml
  format: yaml
  label: Pagerender Tools API
  slug: pagerender-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagerender-io/openapi/pagerender-io-tools-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pagerender.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 13:47:39 2027 GMT
  host: pagerender.io
  hsts: true
  hsts_max_age: 31536000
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
name: Pagerender Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pagerender, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Pagerender
provider_slug: pagerender-io
slug: pagerender-io-domain-security
source_filename: pagerender-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pagerender.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 13:47:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pagerender.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pagerender-io/security/pagerender-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Prerendering
- SEO
- AI Crawlers
- Web Rendering
- Indexing
- Caching
- MCP
---
