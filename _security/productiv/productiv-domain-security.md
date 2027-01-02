---
api_specs:
- filename: productiv-app-details-api-openapi.yml
  format: yaml
  label: Productiv App Details API
  slug: productiv-app-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productiv/openapi/productiv-app-details-api-openapi.yml
- filename: productiv-app-summaries-api-openapi.yml
  format: yaml
  label: Productiv App Summaries API
  slug: productiv-app-summaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productiv/openapi/productiv-app-summaries-api-openapi.yml
- filename: productiv-applications-api-openapi.yml
  format: yaml
  label: Productiv Applications API
  slug: productiv-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productiv/openapi/productiv-applications-api-openapi.yml
- filename: productiv-audit-events-api-openapi.yml
  format: yaml
  label: Productiv Audit Events API
  slug: productiv-audit-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productiv/openapi/productiv-audit-events-api-openapi.yml
- filename: productiv-authentication-api-openapi.yml
  format: yaml
  label: Productiv Authentication API
  slug: productiv-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productiv/openapi/productiv-authentication-api-openapi.yml
- filename: productiv-batch-upload-api-openapi.yml
  format: yaml
  label: Productiv Batch Upload API
  slug: productiv-batch-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productiv/openapi/productiv-batch-upload-api-openapi.yml
- filename: productiv-org-chart-api-openapi.yml
  format: yaml
  label: Productiv Org Chart API
  slug: productiv-org-chart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productiv/openapi/productiv-org-chart-api-openapi.yml
- filename: productiv-provisioned-users-api-openapi.yml
  format: yaml
  label: Productiv Provisioned Users API
  slug: productiv-provisioned-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productiv/openapi/productiv-provisioned-users-api-openapi.yml
- filename: productiv-provisioning-workflows-api-openapi.yml
  format: yaml
  label: Productiv Provisioning Workflows API
  slug: productiv-provisioning-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productiv/openapi/productiv-provisioning-workflows-api-openapi.yml
- filename: productiv-spend-data-api-openapi.yml
  format: yaml
  label: Productiv Spend Data API
  slug: productiv-spend-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productiv/openapi/productiv-spend-data-api-openapi.yml
- filename: productiv-usage-events-api-openapi.yml
  format: yaml
  label: Productiv Usage Events API
  slug: productiv-usage-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productiv/openapi/productiv-usage-events-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: productiv.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar 10 14:10:21 2027 GMT
  host: www.productiv.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: docs.app.productiv.com
  https: false
  https_record:
    present: false
- host: public-api.productiv.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Productiv Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Productiv, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Productiv
provider_slug: productiv
slug: productiv-domain-security
source_filename: productiv-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.productiv.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 14:10:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.app.productiv.com\n  https_record:\n    present: false\n  https: false\n- host: public-api.productiv.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: productiv.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/productiv/security/productiv-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Application Portfolio
- Provisioning
- SaaS Management
- Spend Management
- Usage Analytics
---
