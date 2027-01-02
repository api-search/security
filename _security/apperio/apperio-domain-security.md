---
api_specs:
- filename: apperio-analytics-api-openapi.yml
  format: yaml
  label: Apperio Analytics API
  slug: apperio-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apperio/openapi/apperio-analytics-api-openapi.yml
- filename: apperio-e-billing-api-openapi.yml
  format: yaml
  label: Apperio E-billing API
  slug: apperio-e-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apperio/openapi/apperio-e-billing-api-openapi.yml
- filename: apperio-filter-api-openapi.yml
  format: yaml
  label: Apperio Filter API
  slug: apperio-filter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apperio/openapi/apperio-filter-api-openapi.yml
- filename: apperio-matter-information-api-openapi.yml
  format: yaml
  label: Apperio Matter information API
  slug: apperio-matter-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apperio/openapi/apperio-matter-information-api-openapi.yml
- filename: apperio-users-api-openapi.yml
  format: yaml
  label: Apperio Users API
  slug: apperio-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apperio/openapi/apperio-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild ";"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: apperio.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - docusign
  - google
hosts:
- cert_expires: Mar 31 23:59:59 2027 GMT
  host: www.apperio.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 23:59:59 2027 GMT
  host: developer.apperio.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  8 07:44:07 2027 GMT
  host: app.apperio.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Apperio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apperio, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Apperio
provider_slug: apperio
slug: apperio-domain-security
source_filename: apperio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.apperio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 31 23:59:59 2027 GMT\n  hsts: false\n- host: developer.apperio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.apperio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  8 07:44:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: apperio.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \";\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - docusign\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apperio/security/apperio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Legal
- E-Billing
- Legal Tech
- Matter Management
- Legal Operations
- Analytics
- Company
---
