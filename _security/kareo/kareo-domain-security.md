---
api_specs:
- filename: kareo-administrative-api-openapi.yml
  format: yaml
  label: Kareo Administrative API
  slug: kareo-administrative-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kareo/openapi/kareo-administrative-api-openapi.yml
- filename: kareo-appointments-api-openapi.yml
  format: yaml
  label: Kareo Appointments API
  slug: kareo-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kareo/openapi/kareo-appointments-api-openapi.yml
- filename: kareo-billing-api-openapi.yml
  format: yaml
  label: Kareo Billing API
  slug: kareo-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kareo/openapi/kareo-billing-api-openapi.yml
- filename: kareo-encounters-api-openapi.yml
  format: yaml
  label: Kareo Encounters API
  slug: kareo-encounters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kareo/openapi/kareo-encounters-api-openapi.yml
- filename: kareo-patients-api-openapi.yml
  format: yaml
  label: Kareo Patients API
  slug: kareo-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kareo/openapi/kareo-patients-api-openapi.yml
- filename: kareo-providers-api-openapi.yml
  format: yaml
  label: Kareo Providers API
  slug: kareo-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kareo/openapi/kareo-providers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:netops-team@kareo.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kareo.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - microsoft
  - stripe
- bimi: true
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tebra.com
  mta_sts: true
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Feb 27 00:06:29 2027 GMT
  host: www.kareo.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 23:59:59 2027 GMT
  host: helpme.tebra.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun  6 16:29:04 2027 GMT
  host: webservice.kareo.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kareo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kareo, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Kareo
provider_slug: kareo
slug: kareo-domain-security
source_filename: kareo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kareo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 00:06:29 2027 GMT\n  hsts: false\n- host: helpme.tebra.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: webservice.kareo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  6 16:29:04 2027 GMT\n  hsts: null\ndomains:\n- domain: kareo.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:netops-team@kareo.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\
  \n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: tebra.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 4\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kareo/security/kareo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Healthcare
- Medical Software
- Electronic Health Records
- Practice Management
- Medical Billing
- Patient Scheduling
- Clinical Data
- Insurance Eligibility
- HIPAA
---
