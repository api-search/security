---
api_specs:
- filename: nav-no-feed-api-openapi.yml
  format: yaml
  label: NAV (Norwegian Labour and Welfare Administration) Feed API
  slug: nav-no-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nav-no/openapi/nav-no-feed-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "buypass.com"
  - 0 iodef "mailto:hostmaster@nav.no"
  - 0 issue "sectigo.com"
  - 0 issue "digicert.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: nav.no
  mta_sts: true
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - ahrefs
  - apple
  - atlassian
  - google
  - slack
hosts:
- cert_expires: Feb 24 23:59:59 2027 GMT
  host: www.nav.no
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: pam-stilling-feed.nav.no
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: NAV (Norwegian Labour and Welfare Administration) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NAV (Norwegian Labour and Welfare Administration), probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: NAV (Norwegian Labour and Welfare Administration)
provider_slug: nav-no
slug: nav-no-domain-security
source_filename: nav-no-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nav.no\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: pam-stilling-feed.nav.no\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: nav.no\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"buypass.com\"\n  - 0 iodef \"mailto:hostmaster@nav.no\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - apple\n  - atlassian\n  - google\n  - slack\n  mx: 2\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nav-no/security/nav-no-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
- Government
- Employment
- Job Vacancies
- Public Sector
- Norway
- Welfare
---
