---
api_specs:
- filename: johnson-and-johnson-devices-api-openapi.yml
  format: yaml
  label: Johnson & Johnson Devices API
  slug: johnson-and-johnson-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johnson-and-johnson/openapi/johnson-and-johnson-devices-api-openapi.yml
- filename: johnson-and-johnson-glucose-readings-api-openapi.yml
  format: yaml
  label: Johnson & Johnson Glucose Readings API
  slug: johnson-and-johnson-glucose-readings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johnson-and-johnson/openapi/johnson-and-johnson-glucose-readings-api-openapi.yml
- filename: johnson-and-johnson-patients-api-openapi.yml
  format: yaml
  label: Johnson & Johnson Patients API
  slug: johnson-and-johnson-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johnson-and-johnson/openapi/johnson-and-johnson-patients-api-openapi.yml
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
  domain: jnj.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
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
  domain: lifescan.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Jan 21 23:59:59 2027 GMT
  host: www.jnj.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.lifescan.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Johnson & Johnson Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Johnson & Johnson, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Johnson & Johnson
provider_slug: johnson-and-johnson
slug: johnson-and-johnson-domain-security
source_filename: johnson-and-johnson-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.jnj.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 23:59:59 2027 GMT\n  hsts: false\n- host: api.lifescan.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: jnj.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: lifescan.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/johnson-and-johnson/security/johnson-and-johnson-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Healthcare
- Medical Devices
- Diabetes
- Blood Glucose
- Pharmaceuticals
- Fortune 100
---
