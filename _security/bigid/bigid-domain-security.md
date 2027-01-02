---
api_specs:
- filename: bigid-authentication-api-openapi.yml
  format: yaml
  label: BigID Authentication API
  slug: bigid-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bigid/openapi/bigid-authentication-api-openapi.yml
- filename: bigid-data-sources-api-openapi.yml
  format: yaml
  label: BigID Data Sources API
  slug: bigid-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bigid/openapi/bigid-data-sources-api-openapi.yml
- filename: bigid-scans-api-openapi.yml
  format: yaml
  label: BigID Scans API
  slug: bigid-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bigid/openapi/bigid-scans-api-openapi.yml
- filename: bigid-dsar-api-openapi.yml
  format: yaml
  label: BigID DSAR API
  slug: bigid-dsar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bigid/openapi/bigid-dsar-api-openapi.yml
- filename: bigid-actionable-insights-api-openapi.yml
  format: yaml
  label: BigID Actionable Insights API
  slug: bigid-actionable-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bigid/openapi/bigid-actionable-insights-api-openapi.yml
- filename: bigid-catalog-api-openapi.yml
  format: yaml
  label: BigID Catalog API
  slug: bigid-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bigid/openapi/bigid-catalog-api-openapi.yml
- filename: bigid-clusters-api-openapi.yml
  format: yaml
  label: BigID Clusters API
  slug: bigid-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bigid/openapi/bigid-clusters-api-openapi.yml
- filename: bigid-connector-templates-api-openapi.yml
  format: yaml
  label: BigID Connector Templates API
  slug: bigid-connector-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bigid/openapi/bigid-connector-templates-api-openapi.yml
- filename: bigid-metadata-export-api-openapi.yml
  format: yaml
  label: BigID Metadata Export API
  slug: bigid-metadata-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bigid/openapi/bigid-metadata-export-api-openapi.yml
- filename: bigid-scan-profiles-api-openapi.yml
  format: yaml
  label: BigID Scan Profiles API
  slug: bigid-scan-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bigid/openapi/bigid-scan-profiles-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: bigid.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - miro
  - openai
  - zoom
hosts:
- cert_expires: Mar  4 05:09:10 2027 GMT
  host: www.bigid.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  4 07:01:23 2027 GMT
  host: bigid.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  4 15:27:52 2027 GMT
  host: developer.bigid.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: BigID Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BigID, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: BigID
provider_slug: bigid
slug: bigid-domain-security
source_filename: bigid-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bigid.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 05:09:10 2027 GMT\n  hsts: null\n- host: bigid.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 07:01:23 2027 GMT\n  hsts: null\n- host: developer.bigid.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 15:27:52 2027 GMT\n  hsts: null\ndomains:\n- domain: bigid.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - miro\n  - openai\n\
  \  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bigid/security/bigid-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Data Security
- DSPM
- DLP
- Privacy
- AI Security
- Data Catalog
- DSAR
- Data Discovery
- Compliance
---
