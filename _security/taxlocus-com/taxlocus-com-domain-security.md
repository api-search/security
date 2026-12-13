---
api_specs:
- filename: taxlocus-com-change-history-api-openapi.yml
  format: yaml
  label: TaxLocus Change history API
  slug: taxlocus-com-change-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxlocus-com/openapi/taxlocus-com-change-history-api-openapi.yml
- filename: taxlocus-com-compliance-api-openapi.yml
  format: yaml
  label: TaxLocus Compliance API
  slug: taxlocus-com-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxlocus-com/openapi/taxlocus-com-compliance-api-openapi.yml
- filename: taxlocus-com-lookup-exceptions-api-openapi.yml
  format: yaml
  label: TaxLocus Lookup exceptions API
  slug: taxlocus-com-lookup-exceptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxlocus-com/openapi/taxlocus-com-lookup-exceptions-api-openapi.yml
- filename: taxlocus-com-nexus-api-openapi.yml
  format: yaml
  label: TaxLocus Nexus API
  slug: taxlocus-com-nexus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxlocus-com/openapi/taxlocus-com-nexus-api-openapi.yml
- filename: taxlocus-com-public-api-openapi.yml
  format: yaml
  label: TaxLocus Public API
  slug: taxlocus-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxlocus-com/openapi/taxlocus-com-public-api-openapi.yml
- filename: taxlocus-com-rates-api-openapi.yml
  format: yaml
  label: TaxLocus Rates API
  slug: taxlocus-com-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxlocus-com/openapi/taxlocus-com-rates-api-openapi.yml
- filename: taxlocus-com-system-api-openapi.yml
  format: yaml
  label: TaxLocus System API
  slug: taxlocus-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxlocus-com/openapi/taxlocus-com-system-api-openapi.yml
- filename: taxlocus-com-webhooks-api-openapi.yml
  format: yaml
  label: TaxLocus Webhooks API
  slug: taxlocus-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxlocus-com/openapi/taxlocus-com-webhooks-api-openapi.yml
- filename: taxlocus-com-workpapers-api-openapi.yml
  format: yaml
  label: TaxLocus Workpapers API
  slug: taxlocus-com-workpapers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxlocus-com/openapi/taxlocus-com-workpapers-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: taxlocus.com
  spf: true
hosts:
- cert_expires: Feb  9 06:34:11 2027 GMT
  host: taxlocus.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TaxLocus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TaxLocus, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: TaxLocus
provider_slug: taxlocus-com
slug: taxlocus-com-domain-security
source_filename: taxlocus-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: taxlocus.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 06:34:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: taxlocus.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/taxlocus-com/security/taxlocus-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Sales Tax
- nexus tracking
- Integration
- Open Data
---
