---
api_specs:
- filename: open-payments-datastore-query-api-openapi.yml
  format: yaml
  label: CMS Open Payments Datastore Query API
  slug: open-payments-datastore-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-payments/openapi/open-payments-datastore-query-api-openapi.yml
- filename: open-payments-datastore-sql-api-openapi.yml
  format: yaml
  label: CMS Open Payments Datastore SQL API
  slug: open-payments-datastore-sql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-payments/openapi/open-payments-datastore-sql-api-openapi.yml
- filename: open-payments-download-api-openapi.yml
  format: yaml
  label: CMS Open Payments Download API
  slug: open-payments-download-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-payments/openapi/open-payments-download-api-openapi.yml
- filename: open-payments-metastore-api-openapi.yml
  format: yaml
  label: CMS Open Payments Metastore API
  slug: open-payments-metastore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-payments/openapi/open-payments-metastore-api-openapi.yml
- filename: open-payments-search-api-openapi.yml
  format: yaml
  label: CMS Open Payments Search API
  slug: open-payments-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-payments/openapi/open-payments-search-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: true
  domain: cms.gov
  spf: true
hosts:
- cert_expires: May 29 23:59:59 2027 GMT
  host: openpaymentsdata.cms.gov
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CMS Open Payments Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CMS Open Payments, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: CMS Open Payments
provider_slug: open-payments
slug: open-payments-domain-security
source_filename: open-payments-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: openpaymentsdata.cms.gov\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: cms.gov\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/open-payments/security/open-payments-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Government Data
- Healthcare
- Open Data
- Transparency
- Payments
- Clinical Data
- Physicians
- Open Government
- Public Sector
---
