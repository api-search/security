---
api_specs:
- filename: kilotest-com-awaittest-api-openapi.yml
  format: yaml
  label: Kilotest Await Test API
  slug: kilotest-com-awaittest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kilotest-com/openapi/kilotest-com-awaittest-api-openapi.yml
- filename: kilotest-com-getreport-api-openapi.yml
  format: yaml
  label: Kilotest Get Report API
  slug: kilotest-com-getreport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kilotest-com/openapi/kilotest-com-getreport-api-openapi.yml
- filename: kilotest-com-listdiagnoses-api-openapi.yml
  format: yaml
  label: Kilotest List Diagnoses API
  slug: kilotest-com-listdiagnoses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kilotest-com/openapi/kilotest-com-listdiagnoses-api-openapi.yml
- filename: kilotest-com-listissues-api-openapi.yml
  format: yaml
  label: Kilotest List Issues API
  slug: kilotest-com-listissues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kilotest-com/openapi/kilotest-com-listissues-api-openapi.yml
- filename: kilotest-com-listpages-api-openapi.yml
  format: yaml
  label: Kilotest List Pages API
  slug: kilotest-com-listpages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kilotest-com/openapi/kilotest-com-listpages-api-openapi.yml
- filename: kilotest-com-listsites-api-openapi.yml
  format: yaml
  label: Kilotest List Sites API
  slug: kilotest-com-listsites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kilotest-com/openapi/kilotest-com-listsites-api-openapi.yml
- filename: kilotest-com-listviolators-api-openapi.yml
  format: yaml
  label: Kilotest List Violators API
  slug: kilotest-com-listviolators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kilotest-com/openapi/kilotest-com-listviolators-api-openapi.yml
- filename: kilotest-com-questiondiagnosis-api-openapi.yml
  format: yaml
  label: Kilotest Question Diagnosis API
  slug: kilotest-com-questiondiagnosis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kilotest-com/openapi/kilotest-com-questiondiagnosis-api-openapi.yml
- filename: kilotest-com-requestfeature-api-openapi.yml
  format: yaml
  label: Kilotest Request Feature API
  slug: kilotest-com-requestfeature-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kilotest-com/openapi/kilotest-com-requestfeature-api-openapi.yml
- filename: kilotest-com-requestnewtest-api-openapi.yml
  format: yaml
  label: Kilotest Request New Test API
  slug: kilotest-com-requestnewtest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kilotest-com/openapi/kilotest-com-requestnewtest-api-openapi.yml
- filename: kilotest-com-requestretest-api-openapi.yml
  format: yaml
  label: Kilotest Request Retest API
  slug: kilotest-com-requestretest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kilotest-com/openapi/kilotest-com-requestretest-api-openapi.yml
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
  domain: kilotest.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 08:04:25 2027 GMT
  host: kilotest.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Kilotest Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kilotest, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Kilotest
provider_slug: kilotest-com
slug: kilotest-com-domain-security
source_filename: kilotest-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kilotest.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 08:04:25 2027 GMT\n  hsts: false\ndomains:\n- domain: kilotest.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kilotest-com/security/kilotest-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Front‑end testing
- Accessibility
- Usability
- Web Standards
- Ensemble testing
---
