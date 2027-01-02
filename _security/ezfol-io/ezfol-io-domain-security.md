---
api_specs:
- filename: ezfol-io-analysis-api-openapi.yml
  format: yaml
  label: EZFol.io Analysis API
  slug: ezfol-io-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezfol-io/openapi/ezfol-io-analysis-api-openapi.yml
- filename: ezfol-io-chart-api-openapi.yml
  format: yaml
  label: EZFol.io Chart API
  slug: ezfol-io-chart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezfol-io/openapi/ezfol-io-chart-api-openapi.yml
- filename: ezfol-io-crypto-api-openapi.yml
  format: yaml
  label: EZFol.io Crypto API
  slug: ezfol-io-crypto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezfol-io/openapi/ezfol-io-crypto-api-openapi.yml
- filename: ezfol-io-markets-api-openapi.yml
  format: yaml
  label: EZFol.io Markets API
  slug: ezfol-io-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezfol-io/openapi/ezfol-io-markets-api-openapi.yml
- filename: ezfol-io-portfolio-api-openapi.yml
  format: yaml
  label: EZFol.io Portfolio API
  slug: ezfol-io-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezfol-io/openapi/ezfol-io-portfolio-api-openapi.yml
- filename: ezfol-io-query-api-openapi.yml
  format: yaml
  label: EZFol.io Query API
  slug: ezfol-io-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezfol-io/openapi/ezfol-io-query-api-openapi.yml
- filename: ezfol-io-stock-api-openapi.yml
  format: yaml
  label: EZFol.io Stock API
  slug: ezfol-io-stock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezfol-io/openapi/ezfol-io-stock-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ezfol.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 12 09:39:07 2027 GMT
  host: ezfol.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: EZFol.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EZFol.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: EZFol.io
provider_slug: ezfol-io
slug: ezfol-io-domain-security
source_filename: ezfol-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ezfol.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 09:39:07 2027 GMT\n  hsts: false\ndomains:\n- domain: ezfol.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ezfol-io/security/ezfol-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Financial Advisors
- Portfolio Management
- Wealth Management
- Investment Analytics
- Market Data
- MCP
- Reporting
---
