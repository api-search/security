---
api_specs:
- filename: 42crunch-health-api-openapi.yml
  format: yaml
  label: 42Crunch Health API
  slug: 42crunch-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/42crunch/openapi/42crunch-health-api-openapi.yml
- filename: 42crunch-jobs-api-openapi.yml
  format: yaml
  label: 42Crunch Jobs API
  slug: 42crunch-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/42crunch/openapi/42crunch-jobs-api-openapi.yml
- filename: 42crunch-logs-api-openapi.yml
  format: yaml
  label: 42Crunch Logs API
  slug: 42crunch-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/42crunch/openapi/42crunch-logs-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "digicert.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: 42crunch.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - docusign
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Feb  4 04:15:59 2027 GMT
  host: 42crunch.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 08:06:29 2027 GMT
  host: docs.42crunch.com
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
name: 42Crunch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 42Crunch, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: 42Crunch
provider_slug: 42crunch
slug: 42crunch-domain-security
source_filename: 42crunch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 42crunch.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 04:15:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.42crunch.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 08:06:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: 42crunch.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/42crunch/security/42crunch-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- API Security
- Platform
- Scanning
- Security
- OpenAPI
- DevSecOps
---
