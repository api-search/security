---
api_specs:
- filename: dynamical-org-analyses-api-openapi.yml
  format: yaml
  label: Dynamical Analyses API
  slug: dynamical-org-analyses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dynamical-org/openapi/dynamical-org-analyses-api-openapi.yml
- filename: dynamical-org-data-api-openapi.yml
  format: yaml
  label: Dynamical Data API
  slug: dynamical-org-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dynamical-org/openapi/dynamical-org-data-api-openapi.yml
- filename: dynamical-org-data-products-api-openapi.yml
  format: yaml
  label: Dynamical Data Products API
  slug: dynamical-org-data-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dynamical-org/openapi/dynamical-org-data-products-api-openapi.yml
- filename: dynamical-org-forecasts-api-openapi.yml
  format: yaml
  label: Dynamical Forecasts API
  slug: dynamical-org-forecasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dynamical-org/openapi/dynamical-org-forecasts-api-openapi.yml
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
  domain: dynamical.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Feb 12 23:48:41 2027 GMT
  host: dynamical.org
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 28 18:20:34 2027 GMT
  host: api.dynamical.org
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Dynamical Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dynamical, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Dynamical
provider_slug: dynamical-org
slug: dynamical-org-domain-security
source_filename: dynamical-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dynamical.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 23:48:41 2027 GMT\n  hsts: false\n- host: api.dynamical.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 18:20:34 2027 GMT\n  hsts: false\ndomains:\n- domain: dynamical.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dynamical-org/security/dynamical-org-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Weather
- Climate
- Open Data
- Research
- Not-for-profit
---
