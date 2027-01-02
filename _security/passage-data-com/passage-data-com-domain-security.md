---
api_specs:
- filename: passage-data-com-audit-api-openapi.yml
  format: yaml
  label: Passage Data Audit API
  slug: passage-data-com-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-audit-api-openapi.yml
- filename: passage-data-com-certificate-api-openapi.yml
  format: yaml
  label: Passage Data Certificate API
  slug: passage-data-com-certificate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-certificate-api-openapi.yml
- filename: passage-data-com-check-api-openapi.yml
  format: yaml
  label: Passage Data Check API
  slug: passage-data-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-check-api-openapi.yml
- filename: passage-data-com-cite-api-openapi.yml
  format: yaml
  label: Passage Data Cite API
  slug: passage-data-com-cite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-cite-api-openapi.yml
- filename: passage-data-com-designations-api-openapi.yml
  format: yaml
  label: Passage Data Designations API
  slug: passage-data-com-designations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-designations-api-openapi.yml
- filename: passage-data-com-dmr-api-openapi.yml
  format: yaml
  label: Passage Data Dmr API
  slug: passage-data-com-dmr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-dmr-api-openapi.yml
- filename: passage-data-com-dwc-api-openapi.yml
  format: yaml
  label: Passage Data Dwc API
  slug: passage-data-com-dwc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-dwc-api-openapi.yml
- filename: passage-data-com-export-api-openapi.yml
  format: yaml
  label: Passage Data Export API
  slug: passage-data-com-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-export-api-openapi.yml
- filename: passage-data-com-exposure-api-openapi.yml
  format: yaml
  label: Passage Data Exposure API
  slug: passage-data-com-exposure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-exposure-api-openapi.yml
- filename: passage-data-com-fetch-api-openapi.yml
  format: yaml
  label: Passage Data Fetch API
  slug: passage-data-com-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-fetch-api-openapi.yml
- filename: passage-data-com-limits-api-openapi.yml
  format: yaml
  label: Passage Data Limits API
  slug: passage-data-com-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-limits-api-openapi.yml
- filename: passage-data-com-permits-api-openapi.yml
  format: yaml
  label: Passage Data Permits API
  slug: passage-data-com-permits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-permits-api-openapi.yml
- filename: passage-data-com-search-api-openapi.yml
  format: yaml
  label: Passage Data Search API
  slug: passage-data-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-search-api-openapi.yml
- filename: passage-data-com-sources-api-openapi.yml
  format: yaml
  label: Passage Data Sources API
  slug: passage-data-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-sources-api-openapi.yml
- filename: passage-data-com-verify-api-openapi.yml
  format: yaml
  label: Passage Data Verify API
  slug: passage-data-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-verify-api-openapi.yml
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
  domain: passage-data.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 12 09:33:34 2027 GMT
  host: passage-data.com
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
name: Passage Data Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Passage Data, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Passage Data
provider_slug: passage-data-com
slug: passage-data-com-domain-security
source_filename: passage-data-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: passage-data.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 09:33:34 2027 GMT\n  hsts: false\ndomains:\n- domain: passage-data.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/passage-data-com/security/passage-data-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Ecology
- Data Management
- Biodiversity
- Conservation
---
