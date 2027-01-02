---
api_specs:
- filename: truework-subpackage-orders-api-openapi.yml
  format: yaml
  label: Truework Subpackage Orders API
  slug: truework-subpackage-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truework/openapi/truework-subpackage-orders-api-openapi.yml
- filename: truework-subpackage-qualificationchecks-api-openapi.yml
  format: yaml
  label: Truework Subpackage Qualification Checks API
  slug: truework-subpackage-qualificationchecks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truework/openapi/truework-subpackage-qualificationchecks-api-openapi.yml
- filename: truework-subpackage-reports-api-openapi.yml
  format: yaml
  label: Truework Subpackage Reports API
  slug: truework-subpackage-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truework/openapi/truework-subpackage-reports-api-openapi.yml
- filename: truework-subpackage-tenantproperties-api-openapi.yml
  format: yaml
  label: Truework Subpackage Tenant Properties API
  slug: truework-subpackage-tenantproperties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truework/openapi/truework-subpackage-tenantproperties-api-openapi.yml
- filename: truework-truework-webhooks-api-openapi.yml
  format: yaml
  label: Truework Webhooks API
  slug: truework-truework-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truework/openapi/truework-truework-webhooks-api-openapi.yml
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
  domain: truework.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: true
  txt_verifications: []
hosts:
- cert_expires: Jun 28 14:16:10 2027 GMT
  host: www.truework.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 28 14:16:10 2027 GMT
  host: js.truework.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 11 23:59:59 2027 GMT
  host: api.truework.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Truework Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Truework, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Truework
provider_slug: truework
slug: truework-domain-security
source_filename: truework-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.truework.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 28 14:16:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: js.truework.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 28 14:16:10 2027 GMT\n  hsts: null\n- host: api.truework.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 11 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: truework.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/truework/security/truework-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Verification
- Income Verification
- Employment Verification
- VOIE
- Mortgage
- Lending
- Credit Union
- Identity
- KYC
- Fintech
---
