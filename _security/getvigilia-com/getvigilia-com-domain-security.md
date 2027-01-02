---
api_specs:
- filename: getvigilia-com-account-api-openapi.yml
  format: yaml
  label: Vigilia Account API
  slug: getvigilia-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getvigilia-com/openapi/getvigilia-com-account-api-openapi.yml
- filename: getvigilia-com-apps-api-openapi.yml
  format: yaml
  label: Vigilia Apps API
  slug: getvigilia-com-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getvigilia-com/openapi/getvigilia-com-apps-api-openapi.yml
- filename: getvigilia-com-errors-api-openapi.yml
  format: yaml
  label: Vigilia Errors API
  slug: getvigilia-com-errors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getvigilia-com/openapi/getvigilia-com-errors-api-openapi.yml
- filename: getvigilia-com-incidents-api-openapi.yml
  format: yaml
  label: Vigilia Incidents API
  slug: getvigilia-com-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getvigilia-com/openapi/getvigilia-com-incidents-api-openapi.yml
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
  domain: getvigilia.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 11:03:20 2027 GMT
  host: getvigilia.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 11:03:20 2027 GMT
  host: app.getvigilia.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Vigilia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vigilia, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Vigilia
provider_slug: getvigilia-com
slug: getvigilia-com-domain-security
source_filename: getvigilia-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getvigilia.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 11:03:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: app.getvigilia.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 11:03:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: getvigilia.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getvigilia-com/security/getvigilia-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Monitoring
- DevOps
- Observability
- Company
---
