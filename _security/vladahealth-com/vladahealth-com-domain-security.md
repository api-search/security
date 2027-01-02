---
api_specs:
- filename: vladahealth-com-billing-api-openapi.yml
  format: yaml
  label: Vlada Health Billing API
  slug: vladahealth-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vladahealth-com/openapi/vladahealth-com-billing-api-openapi.yml
- filename: vladahealth-com-employer-api-openapi.yml
  format: yaml
  label: Vlada Health Employer API
  slug: vladahealth-com-employer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vladahealth-com/openapi/vladahealth-com-employer-api-openapi.yml
- filename: vladahealth-com-health-api-openapi.yml
  format: yaml
  label: Vlada Health Health API
  slug: vladahealth-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vladahealth-com/openapi/vladahealth-com-health-api-openapi.yml
- filename: vladahealth-com-identity-api-openapi.yml
  format: yaml
  label: Vlada Health Identity API
  slug: vladahealth-com-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vladahealth-com/openapi/vladahealth-com-identity-api-openapi.yml
- filename: vladahealth-com-plan-market-api-openapi.yml
  format: yaml
  label: Vlada Health Plan Market API
  slug: vladahealth-com-plan-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vladahealth-com/openapi/vladahealth-com-plan-market-api-openapi.yml
- filename: vladahealth-com-plan-record-api-openapi.yml
  format: yaml
  label: Vlada Health Plan Record API
  slug: vladahealth-com-plan-record-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vladahealth-com/openapi/vladahealth-com-plan-record-api-openapi.yml
- filename: vladahealth-com-price-proofs-api-openapi.yml
  format: yaml
  label: Vlada Health Price Proofs API
  slug: vladahealth-com-price-proofs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vladahealth-com/openapi/vladahealth-com-price-proofs-api-openapi.yml
- filename: vladahealth-com-proofs-api-openapi.yml
  format: yaml
  label: Vlada Health Proofs API
  slug: vladahealth-com-proofs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vladahealth-com/openapi/vladahealth-com-proofs-api-openapi.yml
- filename: vladahealth-com-pulse-api-openapi.yml
  format: yaml
  label: Vlada Health Pulse API
  slug: vladahealth-com-pulse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vladahealth-com/openapi/vladahealth-com-pulse-api-openapi.yml
- filename: vladahealth-com-tools-api-openapi.yml
  format: yaml
  label: Vlada Health Tools API
  slug: vladahealth-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vladahealth-com/openapi/vladahealth-com-tools-api-openapi.yml
- filename: vladahealth-com-usage-api-openapi.yml
  format: yaml
  label: Vlada Health Usage API
  slug: vladahealth-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vladahealth-com/openapi/vladahealth-com-usage-api-openapi.yml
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
  domain: vladahealth.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 09:52:46 2027 GMT
  host: www.vladahealth.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 18 11:50:27 2027 GMT
  host: api.vladahealth.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Vlada Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vlada Health, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Vlada Health
provider_slug: vladahealth-com
slug: vladahealth-com-domain-security
source_filename: vladahealth-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.vladahealth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 09:52:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.vladahealth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 18 11:50:27 2027 GMT\n  hsts: null\ndomains:\n- domain: vladahealth.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vladahealth-com/security/vladahealth-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Healthcare
- Data
- Medicare
- Analytics
---
