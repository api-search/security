---
api_specs:
- filename: bodytrace-alerts-api-openapi.yml
  format: yaml
  label: BodyTrace Alerts API
  slug: bodytrace-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bodytrace/openapi/bodytrace-alerts-api-openapi.yml
- filename: bodytrace-data-messages-api-openapi.yml
  format: yaml
  label: BodyTrace Data Messages API
  slug: bodytrace-data-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bodytrace/openapi/bodytrace-data-messages-api-openapi.yml
- filename: bodytrace-devices-api-openapi.yml
  format: yaml
  label: BodyTrace Devices API
  slug: bodytrace-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bodytrace/openapi/bodytrace-devices-api-openapi.yml
- filename: bodytrace-observations-api-openapi.yml
  format: yaml
  label: BodyTrace Observations API
  slug: bodytrace-observations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bodytrace/openapi/bodytrace-observations-api-openapi.yml
- filename: bodytrace-provisioning-api-openapi.yml
  format: yaml
  label: BodyTrace Provisioning API
  slug: bodytrace-provisioning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bodytrace/openapi/bodytrace-provisioning-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild ";"
  - 0 issue "thawte.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: bodytrace.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 16 23:12:41 2027 GMT
  host: www.bodytrace.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  9 23:59:59 2027 GMT
  host: us.data.bodytrace.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: eu.data.bodytrace.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: BodyTrace Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BodyTrace, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: BodyTrace
provider_slug: bodytrace
slug: bodytrace-domain-security
source_filename: bodytrace-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bodytrace.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 23:12:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: us.data.bodytrace.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  9 23:59:59 2027 GMT\n  hsts: null\n- host: eu.data.bodytrace.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: bodytrace.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \";\"\n  - 0 issue \"thawte.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bodytrace/security/bodytrace-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Remote Patient Monitoring
- RPM
- Cellular
- Medical Devices
- Digital Health
- Blood Pressure
- Connected Devices
- IoT
---
