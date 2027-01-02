---
api_specs:
- filename: tenderapi-fr-auth-api-openapi.yml
  format: yaml
  label: tenderapi-fr Auth API
  slug: tenderapi-fr-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenderapi-fr/openapi/tenderapi-fr-auth-api-openapi.yml
- filename: tenderapi-fr-awards-api-openapi.yml
  format: yaml
  label: tenderapi-fr Awards API
  slug: tenderapi-fr-awards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenderapi-fr/openapi/tenderapi-fr-awards-api-openapi.yml
- filename: tenderapi-fr-billing-api-openapi.yml
  format: yaml
  label: tenderapi-fr Billing API
  slug: tenderapi-fr-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenderapi-fr/openapi/tenderapi-fr-billing-api-openapi.yml
- filename: tenderapi-fr-health-api-openapi.yml
  format: yaml
  label: tenderapi-fr Health API
  slug: tenderapi-fr-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenderapi-fr/openapi/tenderapi-fr-health-api-openapi.yml
- filename: tenderapi-fr-keys-api-openapi.yml
  format: yaml
  label: tenderapi-fr Keys API
  slug: tenderapi-fr-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenderapi-fr/openapi/tenderapi-fr-keys-api-openapi.yml
- filename: tenderapi-fr-profiles-api-openapi.yml
  format: yaml
  label: tenderapi-fr Profiles API
  slug: tenderapi-fr-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenderapi-fr/openapi/tenderapi-fr-profiles-api-openapi.yml
- filename: tenderapi-fr-renewals-api-openapi.yml
  format: yaml
  label: tenderapi-fr Renewals API
  slug: tenderapi-fr-renewals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenderapi-fr/openapi/tenderapi-fr-renewals-api-openapi.yml
- filename: tenderapi-fr-tenders-api-openapi.yml
  format: yaml
  label: tenderapi-fr Tenders API
  slug: tenderapi-fr-tenders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenderapi-fr/openapi/tenderapi-fr-tenders-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: tenderapi.fr
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 13:12:09 2027 GMT
  host: tenderapi.fr
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: tenderapi-fr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for tenderapi-fr, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: tenderapi-fr
provider_slug: tenderapi-fr
slug: tenderapi-fr-domain-security
source_filename: tenderapi-fr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tenderapi.fr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 13:12:09 2027 GMT\n  hsts: null\ndomains:\n- domain: tenderapi.fr\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tenderapi-fr/security/tenderapi-fr-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Procurement
- Public Data
- France
- Europe
---
