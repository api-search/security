---
api_specs:
- filename: bulksmsdirect-co-za-authentication-api-openapi.yml
  format: yaml
  label: Bulk SMS Direct Authentication API
  slug: bulksmsdirect-co-za-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulksmsdirect-co-za/openapi/bulksmsdirect-co-za-authentication-api-openapi.yml
- filename: bulksmsdirect-co-za-balance-api-openapi.yml
  format: yaml
  label: Bulk SMS Direct Balance API
  slug: bulksmsdirect-co-za-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulksmsdirect-co-za/openapi/bulksmsdirect-co-za-balance-api-openapi.yml
- filename: bulksmsdirect-co-za-bulkmessages-api-openapi.yml
  format: yaml
  label: Bulk SMS Direct Bulk Messages API
  slug: bulksmsdirect-co-za-bulkmessages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulksmsdirect-co-za/openapi/bulksmsdirect-co-za-bulkmessages-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bulksmsdirect.co.za
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 22 08:05:12 2027 GMT
  host: bulksmsdirect.co.za
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Bulk SMS Direct Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bulk SMS Direct, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Bulk SMS Direct
provider_slug: bulksmsdirect-co-za
slug: bulksmsdirect-co-za-domain-security
source_filename: bulksmsdirect-co-za-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bulksmsdirect.co.za\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 22 08:05:12 2027 GMT\n  hsts: false\ndomains:\n- domain: bulksmsdirect.co.za\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bulksmsdirect-co-za/security/bulksmsdirect-co-za-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- SMS
- Messaging
- Bulk SMS
- South Africa
- OTP
- Notification
- Telecommunications
---
