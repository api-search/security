---
api_specs:
- filename: mailsnail-dev-accounts-api-openapi.yml
  format: yaml
  label: MailSnail Accounts API
  slug: mailsnail-dev-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailsnail-dev/openapi/mailsnail-dev-accounts-api-openapi.yml
- filename: mailsnail-dev-letters-api-openapi.yml
  format: yaml
  label: MailSnail Letters API
  slug: mailsnail-dev-letters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailsnail-dev/openapi/mailsnail-dev-letters-api-openapi.yml
- filename: mailsnail-dev-postcards-api-openapi.yml
  format: yaml
  label: MailSnail Postcards API
  slug: mailsnail-dev-postcards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailsnail-dev/openapi/mailsnail-dev-postcards-api-openapi.yml
- filename: mailsnail-dev-preview-api-openapi.yml
  format: yaml
  label: MailSnail Preview API
  slug: mailsnail-dev-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailsnail-dev/openapi/mailsnail-dev-preview-api-openapi.yml
- filename: mailsnail-dev-verify-api-openapi.yml
  format: yaml
  label: MailSnail Verify API
  slug: mailsnail-dev-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailsnail-dev/openapi/mailsnail-dev-verify-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mailsnail.dev
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 18 04:27:11 2027 GMT
  host: mailsnail.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: MailSnail Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MailSnail, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: MailSnail
provider_slug: mailsnail-dev
slug: mailsnail-dev-domain-security
source_filename: mailsnail-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mailsnail.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 04:27:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: mailsnail.dev\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mailsnail-dev/security/mailsnail-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Mail
- Physical
- Automation
---
