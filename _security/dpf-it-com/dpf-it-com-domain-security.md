---
api_specs:
- filename: dpf-it-com-account-api-openapi.yml
  format: yaml
  label: DPF Account API
  slug: dpf-it-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpf-it-com/openapi/dpf-it-com-account-api-openapi.yml
- filename: dpf-it-com-authentication-api-openapi.yml
  format: yaml
  label: DPF Authentication API
  slug: dpf-it-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpf-it-com/openapi/dpf-it-com-authentication-api-openapi.yml
- filename: dpf-it-com-connections-api-openapi.yml
  format: yaml
  label: DPF Connections API
  slug: dpf-it-com-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpf-it-com/openapi/dpf-it-com-connections-api-openapi.yml
- filename: dpf-it-com-contact-api-openapi.yml
  format: yaml
  label: DPF Contact API
  slug: dpf-it-com-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpf-it-com/openapi/dpf-it-com-contact-api-openapi.yml
- filename: dpf-it-com-data-specs-api-openapi.yml
  format: yaml
  label: DPF Data Specs API
  slug: dpf-it-com-data-specs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpf-it-com/openapi/dpf-it-com-data-specs-api-openapi.yml
- filename: dpf-it-com-iceberg-rest-catalog-api-openapi.yml
  format: yaml
  label: DPF Iceberg REST Catalog API
  slug: dpf-it-com-iceberg-rest-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpf-it-com/openapi/dpf-it-com-iceberg-rest-catalog-api-openapi.yml
- filename: dpf-it-com-job-triggers-api-openapi.yml
  format: yaml
  label: DPF Job Triggers API
  slug: dpf-it-com-job-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpf-it-com/openapi/dpf-it-com-job-triggers-api-openapi.yml
- filename: dpf-it-com-mcp-api-openapi.yml
  format: yaml
  label: DPF MCP API
  slug: dpf-it-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpf-it-com/openapi/dpf-it-com-mcp-api-openapi.yml
- filename: dpf-it-com-oauth-2-1-authorization-server-api-openapi.yml
  format: yaml
  label: DPF OAuth 2.1 Authorization Server API
  slug: dpf-it-com-oauth-2-1-authorization-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpf-it-com/openapi/dpf-it-com-oauth-2-1-authorization-server-api-openapi.yml
- filename: dpf-it-com-query-api-openapi.yml
  format: yaml
  label: DPF Query API
  slug: dpf-it-com-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpf-it-com/openapi/dpf-it-com-query-api-openapi.yml
- filename: dpf-it-com-workspaces-api-openapi.yml
  format: yaml
  label: DPF Workspaces API
  slug: dpf-it-com-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpf-it-com/openapi/dpf-it-com-workspaces-api-openapi.yml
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
  domain: dpf-it.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 23:59:59 2027 GMT
  host: www.dpf-it.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  9 03:05:37 2027 GMT
  host: api.dpf-it.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: DPF Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DPF, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: DPF
provider_slug: dpf-it-com
slug: dpf-it-com-domain-security
source_filename: dpf-it-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dpf-it.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 23:59:59 2027 GMT\n  hsts: false\n- host: api.dpf-it.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  9 03:05:37 2027 GMT\n  hsts: null\ndomains:\n- domain: dpf-it.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dpf-it-com/security/dpf-it-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Data
- Artificial Intelligence
- ETL
- Apache Iceberg
- Platform
- Company
---
