---
api_specs:
- filename: found17-com-compare-products-api-openapi.yml
  format: yaml
  label: Found17 Compare Products API
  slug: found17-com-compare-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/found17-com/openapi/found17-com-compare-products-api-openapi.yml
- filename: found17-com-health-api-openapi.yml
  format: yaml
  label: Found17 Health API
  slug: found17-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/found17-com/openapi/found17-com-health-api-openapi.yml
- filename: found17-com-quote-api-openapi.yml
  format: yaml
  label: Found17 Quote API
  slug: found17-com-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/found17-com/openapi/found17-com-quote-api-openapi.yml
- filename: found17-com-services-api-openapi.yml
  format: yaml
  label: Found17 Services API
  slug: found17-com-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/found17-com/openapi/found17-com-services-api-openapi.yml
- filename: found17-com-source-snapshot-api-openapi.yml
  format: yaml
  label: Found17 Source Snapshot API
  slug: found17-com-source-snapshot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/found17-com/openapi/found17-com-source-snapshot-api-openapi.yml
- filename: found17-com-source-watches-api-openapi.yml
  format: yaml
  label: Found17 Source Watches API
  slug: found17-com-source-watches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/found17-com/openapi/found17-com-source-watches-api-openapi.yml
- filename: found17-com-verify-claim-api-openapi.yml
  format: yaml
  label: Found17 Verify Claim API
  slug: found17-com-verify-claim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/found17-com/openapi/found17-com-verify-claim-api-openapi.yml
- filename: found17-com-web-qa-api-openapi.yml
  format: yaml
  label: Found17 Web Qa API
  slug: found17-com-web-qa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/found17-com/openapi/found17-com-web-qa-api-openapi.yml
- filename: found17-com-web-to-product-api-openapi.yml
  format: yaml
  label: Found17 Web To Product API
  slug: found17-com-web-to-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/found17-com/openapi/found17-com-web-to-product-api-openapi.yml
- filename: found17-com-website-audit-api-openapi.yml
  format: yaml
  label: Found17 Website Audit API
  slug: found17-com-website-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/found17-com/openapi/found17-com-website-audit-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: found17.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 26 06:07:06 2027 GMT
  host: found17.com
  hsts: null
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
name: Found17 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Found17, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Found17
provider_slug: found17-com
slug: found17-com-domain-security
source_filename: found17-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: found17.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 06:07:06 2027 GMT\n  hsts: null\ndomains:\n- domain: found17.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/found17-com/security/found17-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Website Audit
- Product Comparison
- claim check
- public web tools
- Agents
- REST API
- MCP
- structured results
---
