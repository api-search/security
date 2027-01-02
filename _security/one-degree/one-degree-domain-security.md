---
api_specs:
- filename: one-degree-housing-api-openapi.yml
  format: yaml
  label: One Degree Housing API
  slug: one-degree-housing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-degree/openapi/one-degree-housing-api-openapi.yml
- filename: one-degree-locations-api-openapi.yml
  format: yaml
  label: One Degree Locations API
  slug: one-degree-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-degree/openapi/one-degree-locations-api-openapi.yml
- filename: one-degree-opportunities-api-openapi.yml
  format: yaml
  label: One Degree Opportunities API
  slug: one-degree-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-degree/openapi/one-degree-opportunities-api-openapi.yml
- filename: one-degree-organizations-api-openapi.yml
  format: yaml
  label: One Degree Organizations API
  slug: one-degree-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-degree/openapi/one-degree-organizations-api-openapi.yml
- filename: one-degree-reference-api-openapi.yml
  format: yaml
  label: One Degree Reference API
  slug: one-degree-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-degree/openapi/one-degree-reference-api-openapi.yml
- filename: one-degree-submissions-api-openapi.yml
  format: yaml
  label: One Degree Submissions API
  slug: one-degree-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-degree/openapi/one-degree-submissions-api-openapi.yml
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
  domain: 1degree.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - apple
  - microsoft
  - slack
hosts:
- cert_expires: Feb 19 17:37:59 2027 GMT
  host: www.1degree.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 21 23:59:59 2027 GMT
  host: data.1degree.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: One Degree Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for One Degree, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: One Degree
provider_slug: one-degree
slug: one-degree-domain-security
source_filename: one-degree-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.1degree.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 17:37:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: data.1degree.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 21 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: 1degree.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - apple\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/one-degree/security/one-degree-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Non-Profit
- Social Services
- Community Resources
- Human Services
- Public-benefit
- Housing
- Open Data
- Civic Tech
---
