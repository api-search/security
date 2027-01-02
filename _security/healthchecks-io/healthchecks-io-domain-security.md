---
api_specs:
- filename: healthchecks-io-5bf66975-d4c7-4bf5-bcc8-b8d8a82ea278-api-openapi.yml
  format: yaml
  label: Healthchecks.io 5Bf66975 D4C7 4Bf5 Bcc8 B8D8A82Ea278 API
  slug: healthchecks-io-5bf66975-d4c7-4bf5-bcc8-b8d8a82ea278-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthchecks-io/openapi/healthchecks-io-5bf66975-d4c7-4bf5-bcc8-b8d8a82ea278-api-openapi.yml
- filename: healthchecks-io-badges-api-openapi.yml
  format: yaml
  label: Healthchecks.io Badges API
  slug: healthchecks-io-badges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthchecks-io/openapi/healthchecks-io-badges-api-openapi.yml
- filename: healthchecks-io-channels-api-openapi.yml
  format: yaml
  label: Healthchecks.io Channels API
  slug: healthchecks-io-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthchecks-io/openapi/healthchecks-io-channels-api-openapi.yml
- filename: healthchecks-io-checks-api-openapi.yml
  format: yaml
  label: Healthchecks.io Checks API
  slug: healthchecks-io-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthchecks-io/openapi/healthchecks-io-checks-api-openapi.yml
- filename: healthchecks-io-fqood6-f4mmnucenztu01w-api-openapi.yml
  format: yaml
  label: Healthchecks.io Fqood6 F4Mmnucenztu01W API
  slug: healthchecks-io-fqood6-f4mmnucenztu01w-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthchecks-io/openapi/healthchecks-io-fqood6-f4mmnucenztu01w-api-openapi.yml
- filename: healthchecks-io-healthchecks-io-api-api-openapi.yml
  format: yaml
  label: Healthchecks.io Healthchecks.io API
  slug: healthchecks-io-healthchecks-io-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthchecks-io/openapi/healthchecks-io-healthchecks-io-api-api-openapi.yml
- filename: healthchecks-io-status-api-openapi.yml
  format: yaml
  label: Healthchecks.io Status API
  slug: healthchecks-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthchecks-io/openapi/healthchecks-io-status-api-openapi.yml
- filename: healthchecks-io-your-uuid-here-api-openapi.yml
  format: yaml
  label: Healthchecks.io Your Uuid Here API
  slug: healthchecks-io-your-uuid-here-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthchecks-io/openapi/healthchecks-io-your-uuid-here-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: healthchecks.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - twilio
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hc-ping.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jul  2 23:59:59 2027 GMT
  host: healthchecks.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jul  2 23:59:59 2027 GMT
  host: hc-ping.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Healthchecks.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Healthchecks.io, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Healthchecks.io
provider_slug: healthchecks-io
slug: healthchecks-io-domain-security
source_filename: healthchecks-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: healthchecks.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: hc-ping.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: healthchecks.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - twilio\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: hc-ping.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\
  \n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/healthchecks-io/security/healthchecks-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Monitoring
- Cron
- DevOps
- Open Source
- Software-as-a-Service
---
