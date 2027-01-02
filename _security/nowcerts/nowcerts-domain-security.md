---
api_specs:
- filename: nowcerts-authentication-api-openapi.yml
  format: yaml
  label: NowCerts Authentication API
  slug: nowcerts-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowcerts/openapi/nowcerts-authentication-api-openapi.yml
- filename: nowcerts-carriers-api-openapi.yml
  format: yaml
  label: NowCerts Carriers API
  slug: nowcerts-carriers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowcerts/openapi/nowcerts-carriers-api-openapi.yml
- filename: nowcerts-endorsements-api-openapi.yml
  format: yaml
  label: NowCerts Endorsements API
  slug: nowcerts-endorsements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowcerts/openapi/nowcerts-endorsements-api-openapi.yml
- filename: nowcerts-insureds-api-openapi.yml
  format: yaml
  label: NowCerts Insureds API
  slug: nowcerts-insureds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowcerts/openapi/nowcerts-insureds-api-openapi.yml
- filename: nowcerts-policies-api-openapi.yml
  format: yaml
  label: NowCerts Policies API
  slug: nowcerts-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowcerts/openapi/nowcerts-policies-api-openapi.yml
- filename: nowcerts-tasks-api-openapi.yml
  format: yaml
  label: NowCerts Tasks API
  slug: nowcerts-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowcerts/openapi/nowcerts-tasks-api-openapi.yml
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
  domain: nowcerts.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Apr  3 23:59:59 2027 GMT
  host: www.nowcerts.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  3 23:59:59 2027 GMT
  host: api.nowcerts.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: NowCerts Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NowCerts, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: NowCerts
provider_slug: nowcerts
slug: nowcerts-domain-security
source_filename: nowcerts-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nowcerts.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: api.nowcerts.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  3 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: nowcerts.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nowcerts/security/nowcerts-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Insurance
- Insurtech
- Agency Management System
- AMS
- Policies
- Insureds
- Certificates of Insurance
- REST
---
