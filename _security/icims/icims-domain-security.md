---
api_specs:
- filename: icims-workflows-api-openapi.yml
  format: yaml
  label: iCIMS Workflows API
  slug: icims-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/icims/openapi/icims-workflows-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "amazon.com"
  - 0 issuewild "certainly.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: icims.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - dropbox
  - google
  - miro
  - stripe
  - zoom
hosts:
- cert_expires: Jan 10 07:33:26 2027 GMT
  host: developer-community.icims.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 22:29:56 2027 GMT
  host: www.icims.com
  hsts: true
  hsts_max_age: 31622400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 23:59:59 2027 GMT
  host: api.icims.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: iCIMS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for iCIMS, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: iCIMS
provider_slug: icims
slug: icims-domain-security
source_filename: icims-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer-community.icims.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 10 07:33:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: www.icims.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 22:29:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31622400\n- host: api.icims.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 24 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: icims.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"certainly.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n\
  \  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  - google\n  - miro\n  - stripe\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/icims/security/icims-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Applicant Tracking
- Human Resources
- Recruiting
- Talent Acquisition
---
