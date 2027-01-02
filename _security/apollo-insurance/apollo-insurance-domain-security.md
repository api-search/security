---
api_specs:
- filename: apollo-insurance-affiliates-api-openapi.yml
  format: yaml
  label: APOLLO Insurance Affiliates API
  slug: apollo-insurance-affiliates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apollo-insurance/openapi/apollo-insurance-affiliates-api-openapi.yml
- filename: apollo-insurance-compliance-api-openapi.yml
  format: yaml
  label: APOLLO Insurance Compliance API
  slug: apollo-insurance-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apollo-insurance/openapi/apollo-insurance-compliance-api-openapi.yml
- filename: apollo-insurance-quote-api-openapi.yml
  format: yaml
  label: APOLLO Insurance Quote API
  slug: apollo-insurance-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apollo-insurance/openapi/apollo-insurance-quote-api-openapi.yml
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
  domain: apollocover.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - apple
  - atlassian
  - google
  - microsoft
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: amazonaws.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Mar 15 23:59:59 2027 GMT
  host: apollocover.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 08:16:17 2027 GMT
  host: docs.apollocover.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  5 23:59:59 2027 GMT
  host: fpl95knwc1.execute-api.ca-central-1.amazonaws.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: APOLLO Insurance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for APOLLO Insurance, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: APOLLO Insurance
provider_slug: apollo-insurance
slug: apollo-insurance-domain-security
source_filename: apollo-insurance-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apollocover.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 23:59:59 2027 GMT\n  hsts: false\n- host: docs.apollocover.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 08:16:17 2027 GMT\n  hsts: null\n- host: fpl95knwc1.execute-api.ca-central-1.amazonaws.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: apollocover.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: amazonaws.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apollo-insurance/security/apollo-insurance-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Insurance
- Canada
- Insurtech
- Brokerage
- Embedded Insurance
- Property and Casualty
- Tenant Insurance
- Quoting
- Distribution
- Compliance
---
