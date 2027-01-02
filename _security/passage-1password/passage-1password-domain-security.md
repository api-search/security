---
api_specs:
- filename: passage-1password-devices-api-openapi.yml
  format: yaml
  label: Passage by 1Password Devices API
  slug: passage-1password-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-1password/openapi/passage-1password-devices-api-openapi.yml
- filename: passage-1password-magic-links-api-openapi.yml
  format: yaml
  label: Passage by 1Password Magic Links API
  slug: passage-1password-magic-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-1password/openapi/passage-1password-magic-links-api-openapi.yml
- filename: passage-1password-tokens-api-openapi.yml
  format: yaml
  label: Passage by 1Password Tokens API
  slug: passage-1password-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-1password/openapi/passage-1password-tokens-api-openapi.yml
- filename: passage-1password-users-api-openapi.yml
  format: yaml
  label: Passage by 1Password Users API
  slug: passage-1password-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-1password/openapi/passage-1password-users-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 iodef "mailto:alerts+caa@agilebits.com"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: 1password.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - openai
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: passage.id
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: passage.1password.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: docs.passage.id
  https: false
  https_record:
    present: false
- host: api.passage.id
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Passage by 1Password Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Passage by 1Password, probed live across 3 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Passage by 1Password
provider_slug: passage-1password
slug: passage-1password-domain-security
source_filename: passage-1password-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: passage.1password.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.passage.id\n  https_record:\n    present: false\n  https: false\n- host: api.passage.id\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: 1password.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:alerts+caa@agilebits.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: passage.id\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/passage-1password/security/passage-1password-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Authentication
- Passkeys
- WebAuthn
- Passwordless
- Identity
- Magic Links
---
