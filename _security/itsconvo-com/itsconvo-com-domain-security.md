---
api_specs:
- filename: itsconvo-com-ai-generation-api-openapi.yml
  format: yaml
  label: Convo AI Generation API
  slug: itsconvo-com-ai-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsconvo-com/openapi/itsconvo-com-ai-generation-api-openapi.yml
- filename: itsconvo-com-calendar-api-openapi.yml
  format: yaml
  label: Convo Calendar API
  slug: itsconvo-com-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsconvo-com/openapi/itsconvo-com-calendar-api-openapi.yml
- filename: itsconvo-com-contacts-api-openapi.yml
  format: yaml
  label: Convo Contacts API
  slug: itsconvo-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsconvo-com/openapi/itsconvo-com-contacts-api-openapi.yml
- filename: itsconvo-com-conversations-api-openapi.yml
  format: yaml
  label: Convo Conversations API
  slug: itsconvo-com-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsconvo-com/openapi/itsconvo-com-conversations-api-openapi.yml
- filename: itsconvo-com-user-api-openapi.yml
  format: yaml
  label: Convo User API
  slug: itsconvo-com-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsconvo-com/openapi/itsconvo-com-user-api-openapi.yml
- filename: itsconvo-com-webhooks-api-openapi.yml
  format: yaml
  label: Convo Webhooks API
  slug: itsconvo-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsconvo-com/openapi/itsconvo-com-webhooks-api-openapi.yml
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
  domain: itsconvo.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 18:15:25 2027 GMT
  host: www.itsconvo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 03:42:26 2027 GMT
  host: docs.itsconvo.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Convo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Convo, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Convo
provider_slug: itsconvo-com
slug: itsconvo-com-domain-security
source_filename: itsconvo-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.itsconvo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 18:15:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.itsconvo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 03:42:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: itsconvo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/itsconvo-com/security/itsconvo-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Sales
- Coaching
- Real-Time
---
