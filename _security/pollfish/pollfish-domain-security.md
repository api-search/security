---
api_specs:
- filename: pollfish-apps-api-openapi.yml
  format: yaml
  label: Pollfish Apps API
  slug: pollfish-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollfish/openapi/pollfish-apps-api-openapi.yml
- filename: pollfish-demographics-api-openapi.yml
  format: yaml
  label: Pollfish Demographics API
  slug: pollfish-demographics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollfish/openapi/pollfish-demographics-api-openapi.yml
- filename: pollfish-logs-api-openapi.yml
  format: yaml
  label: Pollfish Logs API
  slug: pollfish-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollfish/openapi/pollfish-logs-api-openapi.yml
- filename: pollfish-performance-api-openapi.yml
  format: yaml
  label: Pollfish Performance API
  slug: pollfish-performance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollfish/openapi/pollfish-performance-api-openapi.yml
- filename: pollfish-revenue-api-openapi.yml
  format: yaml
  label: Pollfish Revenue API
  slug: pollfish-revenue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollfish/openapi/pollfish-revenue-api-openapi.yml
- filename: pollfish-survey-distribution-api-openapi.yml
  format: yaml
  label: Pollfish Survey Distribution API
  slug: pollfish-survey-distribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollfish/openapi/pollfish-survey-distribution-api-openapi.yml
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
  domain: pollfish.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Mar 15 09:20:53 2027 GMT
  host: www.pollfish.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 09:20:53 2027 GMT
  host: wss.pollfish.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Pollfish Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pollfish, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Pollfish
provider_slug: pollfish
slug: pollfish-domain-security
source_filename: pollfish-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.pollfish.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 09:20:53 2027 GMT\n  hsts: false\n- host: wss.pollfish.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 09:20:53 2027 GMT\n  hsts: false\ndomains:\n- domain: pollfish.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pollfish/security/pollfish-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Surveys
- Market Research
- Mobile
- Monetization
- Offerwall
- Rewarded Ads
- Prodege
---
