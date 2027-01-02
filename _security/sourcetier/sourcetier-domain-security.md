---
api_specs:
- filename: sourcetier-agents-api-openapi.yml
  format: yaml
  label: SourceTier Agents API
  slug: sourcetier-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-agents-api-openapi.yml
- filename: sourcetier-alternatives-api-openapi.yml
  format: yaml
  label: SourceTier Alternatives API
  slug: sourcetier-alternatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-alternatives-api-openapi.yml
- filename: sourcetier-ask-api-openapi.yml
  format: yaml
  label: SourceTier Ask API
  slug: sourcetier-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-ask-api-openapi.yml
- filename: sourcetier-attributes-api-openapi.yml
  format: yaml
  label: SourceTier Attributes API
  slug: sourcetier-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-attributes-api-openapi.yml
- filename: sourcetier-categories-api-openapi.yml
  format: yaml
  label: SourceTier Categories API
  slug: sourcetier-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-categories-api-openapi.yml
- filename: sourcetier-changes-api-openapi.yml
  format: yaml
  label: SourceTier Changes API
  slug: sourcetier-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-changes-api-openapi.yml
- filename: sourcetier-compare-api-openapi.yml
  format: yaml
  label: SourceTier Compare API
  slug: sourcetier-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-compare-api-openapi.yml
- filename: sourcetier-export-api-openapi.yml
  format: yaml
  label: SourceTier Export API
  slug: sourcetier-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-export-api-openapi.yml
- filename: sourcetier-finder-api-openapi.yml
  format: yaml
  label: SourceTier Finder API
  slug: sourcetier-finder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-finder-api-openapi.yml
- filename: sourcetier-integrations-api-openapi.yml
  format: yaml
  label: SourceTier Integrations API
  slug: sourcetier-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-integrations-api-openapi.yml
- filename: sourcetier-methodology-api-openapi.yml
  format: yaml
  label: SourceTier Methodology API
  slug: sourcetier-methodology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-methodology-api-openapi.yml
- filename: sourcetier-organizations-api-openapi.yml
  format: yaml
  label: SourceTier Organizations API
  slug: sourcetier-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-organizations-api-openapi.yml
- filename: sourcetier-products-api-openapi.yml
  format: yaml
  label: SourceTier Products API
  slug: sourcetier-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-products-api-openapi.yml
- filename: sourcetier-products-csv-api-openapi.yml
  format: yaml
  label: SourceTier Products.csv API
  slug: sourcetier-products-csv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-products-csv-api-openapi.yml
- filename: sourcetier-search-api-openapi.yml
  format: yaml
  label: SourceTier Search API
  slug: sourcetier-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-search-api-openapi.yml
- filename: sourcetier-sourcetier-api-api-openapi.yml
  format: yaml
  label: SourceTier SourceTier API
  slug: sourcetier-sourcetier-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-sourcetier-api-api-openapi.yml
- filename: sourcetier-statements-api-openapi.yml
  format: yaml
  label: SourceTier Statements API
  slug: sourcetier-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-statements-api-openapi.yml
- filename: sourcetier-vendors-api-openapi.yml
  format: yaml
  label: SourceTier Vendors API
  slug: sourcetier-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-vendors-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sourcetier.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 14:32:04 2027 GMT
  host: sourcetier.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SourceTier Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SourceTier, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SourceTier
provider_slug: sourcetier
slug: sourcetier-domain-security
source_filename: sourcetier-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sourcetier.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 14:32:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sourcetier.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sourcetier/security/sourcetier-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Software
- Comparison
- Data
---
