---
api_specs:
- filename: cuebiq-conversion-feed-v1-api-openapi.yml
  format: yaml
  label: Cuebiq Conversion Feed V1 API
  slug: cuebiq-conversion-feed-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cuebiq/openapi/cuebiq-conversion-feed-v1-api-openapi.yml
- filename: cuebiq-geoset-api-openapi.yml
  format: yaml
  label: Cuebiq Geoset API
  slug: cuebiq-geoset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cuebiq/openapi/cuebiq-geoset-api-openapi.yml
- filename: cuebiq-kpis-v2-campaign-reports-api-openapi.yml
  format: yaml
  label: Cuebiq KPIs V2 - Campaign Reports API
  slug: cuebiq-kpis-v2-campaign-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cuebiq/openapi/cuebiq-kpis-v2-campaign-reports-api-openapi.yml
- filename: cuebiq-kpis-v2-campaigns-api-openapi.yml
  format: yaml
  label: Cuebiq KPIs V2 - Campaigns API
  slug: cuebiq-kpis-v2-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cuebiq/openapi/cuebiq-kpis-v2-campaigns-api-openapi.yml
- filename: cuebiq-kpis-v2-customer-api-openapi.yml
  format: yaml
  label: Cuebiq KPIs V2 - Customer API
  slug: cuebiq-kpis-v2-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cuebiq/openapi/cuebiq-kpis-v2-customer-api-openapi.yml
- filename: cuebiq-kpis-v2-shared-campaign-reports-api-openapi.yml
  format: yaml
  label: Cuebiq KPIs V2 - Shared Campaign Reports API
  slug: cuebiq-kpis-v2-shared-campaign-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cuebiq/openapi/cuebiq-kpis-v2-shared-campaign-reports-api-openapi.yml
- filename: cuebiq-kpis-v2-shared-campaigns-api-openapi.yml
  format: yaml
  label: Cuebiq KPIs V2 - Shared Campaigns API
  slug: cuebiq-kpis-v2-shared-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cuebiq/openapi/cuebiq-kpis-v2-shared-campaigns-api-openapi.yml
- filename: cuebiq-kpis-v2-shared-reports-api-openapi.yml
  format: yaml
  label: Cuebiq KPIs V2 - Shared Reports API
  slug: cuebiq-kpis-v2-shared-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cuebiq/openapi/cuebiq-kpis-v2-shared-reports-api-openapi.yml
- filename: cuebiq-measurement-v2-api-openapi.yml
  format: yaml
  label: Cuebiq Measurement V2 API
  slug: cuebiq-measurement-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cuebiq/openapi/cuebiq-measurement-v2-api-openapi.yml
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
  domain: cuebiq.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Feb 15 12:40:29 2027 GMT
  host: cuebiq.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 25 23:59:59 2027 GMT
  host: openapi.cuebiq.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 23:59:59 2027 GMT
  host: api.cuebiq.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cuebiq Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cuebiq, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Cuebiq
provider_slug: cuebiq
slug: cuebiq-domain-security
source_filename: cuebiq-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cuebiq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 12:40:29 2027 GMT\n  hsts: false\n- host: openapi.cuebiq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 25 23:59:59 2027 GMT\n  hsts: false\n- host: api.cuebiq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: cuebiq.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/cuebiq/security/cuebiq-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Location Intelligence
- Marketing
- Data Analytics
- Footfall-Measurement
---
