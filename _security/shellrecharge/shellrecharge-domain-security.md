---
api_specs:
- filename: shellrecharge-locations-api-openapi.yml
  format: yaml
  label: ShellRecharge Locations API
  slug: shellrecharge-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shellrecharge/openapi/shellrecharge-locations-api-openapi.yml
- filename: shellrecharge-sessions-api-openapi.yml
  format: yaml
  label: ShellRecharge Sessions API
  slug: shellrecharge-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shellrecharge/openapi/shellrecharge-sessions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: shellrecharge.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - atlassian
  - google
  - microsoft
  - miro
- bimi: true
  caa:
  - 0 issuemail "digicert.com"
  - 0 issue "amazon.com"
  - 0 iodef "mailto:ipladmin@shell.com"
  - 0 issue "godaddy.com"
  - 0 issue "globalsign.com"
  - 0 issue "entrust.net"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: shell.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - adobe
  - atlassian
  - docusign
  - google
  - openai
  - twilio
hosts:
- cert_expires: Jan 29 13:01:59 2027 GMT
  host: shellrecharge.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 28 23:59:59 2027 GMT
  host: developer.shell.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 18 23:59:59 2027 GMT
  host: api.shell.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ShellRecharge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ShellRecharge, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: ShellRecharge
provider_slug: shellrecharge
slug: shellrecharge-domain-security
source_filename: shellrecharge-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shellrecharge.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 13:01:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.shell.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: api.shell.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 18 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: shellrecharge.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: shell.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuemail \"digicert.com\"\n  - 0 issue \"amazon.com\"\n  - 0 iodef \"mailto:ipladmin@shell.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"entrust.net\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - atlassian\n  - docusign\n  - google\n  - openai\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shellrecharge/security/shellrecharge-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- EV Charging
- Electric Vehicles
- Mobility
- OCPI
- Energy
---
