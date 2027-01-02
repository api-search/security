---
api_specs:
- filename: airship-push-api-openapi.yml
  format: yaml
  label: Airship Push API
  slug: airship-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airship/openapi/airship-push-api-openapi.yml
- filename: airship-segments-api-openapi.yml
  format: yaml
  label: Airship Segments API
  slug: airship-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airship/openapi/airship-segments-api-openapi.yml
- filename: airship-reports-api-openapi.yml
  format: yaml
  label: Airship Reports API
  slug: airship-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airship/openapi/airship-reports-api-openapi.yml
- filename: airship-channels-api-openapi.yml
  format: yaml
  label: Airship Channels API
  slug: airship-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airship/openapi/airship-channels-api-openapi.yml
- filename: airship-custom-events-api-openapi.yml
  format: yaml
  label: Airship Custom Events API
  slug: airship-custom-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airship/openapi/airship-custom-events-api-openapi.yml
- filename: airship-lists-api-openapi.yml
  format: yaml
  label: Airship Lists API
  slug: airship-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airship/openapi/airship-lists-api-openapi.yml
- filename: airship-message-center-api-openapi.yml
  format: yaml
  label: Airship Message Center API
  slug: airship-message-center-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airship/openapi/airship-message-center-api-openapi.yml
- filename: airship-named-users-api-openapi.yml
  format: yaml
  label: Airship Named Users API
  slug: airship-named-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airship/openapi/airship-named-users-api-openapi.yml
- filename: airship-push-api-openapi.yml
  format: yaml
  label: Airship Push API
  slug: airship-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airship/openapi/airship-push-api-openapi.yml
- filename: airship-reports-api-openapi.yml
  format: yaml
  label: Airship Reports API
  slug: airship-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airship/openapi/airship-reports-api-openapi.yml
- filename: airship-schedules-api-openapi.yml
  format: yaml
  label: Airship Schedules API
  slug: airship-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airship/openapi/airship-schedules-api-openapi.yml
- filename: airship-segments-api-openapi.yml
  format: yaml
  label: Airship Segments API
  slug: airship-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airship/openapi/airship-segments-api-openapi.yml
- filename: airship-templates-api-openapi.yml
  format: yaml
  label: Airship Templates API
  slug: airship-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airship/openapi/airship-templates-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazonaws.com"
  - 0 issuewild "pki.goog"
  - 0 issue "digicert.com"
  - 0 issue "pki.goog"
  - 0 iodef "mailto:caa@airship.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: airship.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - docusign
  - google
  - openai
  - stripe
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issuewild "pki.goog"
  - 0 issue "digicert.com"
  - 0 issue "pki.goog"
  - 0 iodef "mailto:caa@airship.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: urbanairship.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - docusign
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb 24 14:20:59 2027 GMT
  host: www.airship.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 13:28:55 2027 GMT
  host: docs.airship.com
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 07:34:52 2027 GMT
  host: go.urbanairship.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Airship Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Airship, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Airship
provider_slug: airship
slug: airship-domain-security
source_filename: airship-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.airship.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 14:20:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.airship.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 13:28:55 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: go.urbanairship.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 07:34:52 2027 GMT\n  hsts: null\ndomains:\n- domain: airship.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"amazonaws.com\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"pki.goog\"\n  - 0 iodef \"mailto:caa@airship.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  -\
  \ atlassian\n  - docusign\n  - google\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: urbanairship.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"pki.goog\"\n  - 0 iodef \"mailto:caa@airship.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - openai\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/airship/security/airship-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Notification
- Push
- Email
- Mobile
- CDP
---
