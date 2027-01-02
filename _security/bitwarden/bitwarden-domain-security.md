---
api_specs:
- filename: bitwarden-collections-api-openapi.yml
  format: yaml
  label: Bitwarden Collections API
  slug: bitwarden-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitwarden/openapi/bitwarden-collections-api-openapi.yml
- filename: bitwarden-events-api-openapi.yml
  format: yaml
  label: Bitwarden Events API
  slug: bitwarden-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitwarden/openapi/bitwarden-events-api-openapi.yml
- filename: bitwarden-groups-api-openapi.yml
  format: yaml
  label: Bitwarden Groups API
  slug: bitwarden-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitwarden/openapi/bitwarden-groups-api-openapi.yml
- filename: bitwarden-members-api-openapi.yml
  format: yaml
  label: Bitwarden Members API
  slug: bitwarden-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitwarden/openapi/bitwarden-members-api-openapi.yml
- filename: bitwarden-organization-api-openapi.yml
  format: yaml
  label: Bitwarden Organization API
  slug: bitwarden-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitwarden/openapi/bitwarden-organization-api-openapi.yml
- filename: bitwarden-policies-api-openapi.yml
  format: yaml
  label: Bitwarden Policies API
  slug: bitwarden-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitwarden/openapi/bitwarden-policies-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: bitwarden.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - notion
  - slack
  - stripe
hosts:
- cert_expires: Feb  4 02:22:54 2027 GMT
  host: bitwarden.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 26 05:43:00 2027 GMT
  host: identity.bitwarden.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 26 05:48:09 2027 GMT
  host: scim.bitwarden.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bitwarden Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bitwarden, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Bitwarden
provider_slug: bitwarden
slug: bitwarden-domain-security
source_filename: bitwarden-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bitwarden.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 02:22:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: identity.bitwarden.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 05:43:00 2027 GMT\n  hsts: null\n- host: scim.bitwarden.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 05:48:09 2027 GMT\n  hsts: null\ndomains:\n- domain: bitwarden.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - notion\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bitwarden/security/bitwarden-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Security
- Password Manager
- Open Source
- Vault
- Identity
- SCIM
---
