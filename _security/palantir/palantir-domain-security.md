---
api_specs:
- filename: palantir-admin-groups-api-openapi.yml
  format: yaml
  label: Palantir Admin - Groups API
  slug: palantir-admin-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/palantir/openapi/palantir-admin-groups-api-openapi.yml
- filename: palantir-admin-users-api-openapi.yml
  format: yaml
  label: Palantir Admin - Users API
  slug: palantir-admin-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/palantir/openapi/palantir-admin-users-api-openapi.yml
- filename: palantir-datasets-api-openapi.yml
  format: yaml
  label: Palantir Datasets API
  slug: palantir-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/palantir/openapi/palantir-datasets-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: palantir.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - cisco
  - google
  - notion
  - openai
  - slack
  - stripe
  - twilio
hosts:
- cert_expires: Mar 25 17:00:14 2027 GMT
  host: www.palantir.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Palantir Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Palantir, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Palantir
provider_slug: palantir
slug: palantir-domain-security
source_filename: palantir-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.palantir.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 25 17:00:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: palantir.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - google\n  - notion\n  - openai\n  - slack\n  - stripe\n  - twilio\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/palantir/security/palantir-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Platform
- Data Analytics
- Enterprise
- Government
---
