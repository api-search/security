---
api_specs:
- filename: western-digital-authentication-api-openapi.yml
  format: yaml
  label: western-digital Authentication API
  slug: western-digital-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/western-digital/openapi/western-digital-authentication-api-openapi.yml
- filename: western-digital-configuration-api-openapi.yml
  format: yaml
  label: western-digital Configuration API
  slug: western-digital-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/western-digital/openapi/western-digital-configuration-api-openapi.yml
- filename: western-digital-device-api-openapi.yml
  format: yaml
  label: western-digital Device API
  slug: western-digital-device-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/western-digital/openapi/western-digital-device-api-openapi.yml
- filename: western-digital-files-api-openapi.yml
  format: yaml
  label: western-digital Files API
  slug: western-digital-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/western-digital/openapi/western-digital-files-api-openapi.yml
- filename: western-digital-search-api-openapi.yml
  format: yaml
  label: western-digital Search API
  slug: western-digital-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/western-digital/openapi/western-digital-search-api-openapi.yml
- filename: western-digital-sharing-api-openapi.yml
  format: yaml
  label: western-digital Sharing API
  slug: western-digital-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/western-digital/openapi/western-digital-sharing-api-openapi.yml
- filename: western-digital-user-api-openapi.yml
  format: yaml
  label: western-digital User API
  slug: western-digital-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/western-digital/openapi/western-digital-user-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: westerndigital.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mycloud.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 23:59:59 2027 GMT
  host: www.westerndigital.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 23:59:59 2027 GMT
  host: developer.westerndigital.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: device.mycloud.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Western Digital Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Western Digital, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Western Digital
provider_slug: western-digital
slug: western-digital-domain-security
source_filename: western-digital-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.westerndigital.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: developer.westerndigital.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 23:59:59 2027 GMT\n  hsts: null\n- host: device.mycloud.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: westerndigital.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: mycloud.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n \
  \ spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/western-digital/security/western-digital-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fortune 500
- Storage
- Hard Drives
- Data Center
- Gaming
- Surveillance
- Enterprise
- NAS - Fortune 500
---
