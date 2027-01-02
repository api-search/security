---
api_specs:
- filename: zetaris-auth-api-openapi.yml
  format: yaml
  label: Zetaris Auth API
  slug: zetaris-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zetaris/openapi/zetaris-auth-api-openapi.yml
- filename: zetaris-datacatalog-api-openapi.yml
  format: yaml
  label: Zetaris Data Catalog API
  slug: zetaris-datacatalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zetaris/openapi/zetaris-datacatalog-api-openapi.yml
- filename: zetaris-datamart-api-openapi.yml
  format: yaml
  label: Zetaris Data Mart API
  slug: zetaris-datamart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zetaris/openapi/zetaris-datamart-api-openapi.yml
- filename: zetaris-db-query-api-openapi.yml
  format: yaml
  label: Zetaris DB Query API
  slug: zetaris-db-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zetaris/openapi/zetaris-db-query-api-openapi.yml
- filename: zetaris-lightningdatabase-api-openapi.yml
  format: yaml
  label: Zetaris Lightning Database API
  slug: zetaris-lightningdatabase-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zetaris/openapi/zetaris-lightningdatabase-api-openapi.yml
- filename: zetaris-pipeline-api-openapi.yml
  format: yaml
  label: Zetaris Pipeline API
  slug: zetaris-pipeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zetaris/openapi/zetaris-pipeline-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: zetaris.com
  spf: true
hosts:
- cert_expires: Jan 16 07:12:07 2027 GMT
  host: www.zetaris.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Zetaris Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zetaris, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Zetaris
provider_slug: zetaris
slug: zetaris-domain-security
source_filename: zetaris-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zetaris.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 07:12:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: zetaris.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zetaris/security/zetaris-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Data Virtualization
- Data Analytics
- Artificial Intelligence
- Data Lakehouse
- Data Governance
- Query Federation
---
