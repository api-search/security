---
api_specs:
- filename: kvk-nl-abonnement-api-openapi.yml
  format: yaml
  label: Kamer van Koophandel (KVK) Abonnement API
  slug: kvk-nl-abonnement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kvk-nl/openapi/kvk-nl-abonnement-api-openapi.yml
- filename: kvk-nl-basisprofiel-api-openapi.yml
  format: yaml
  label: Kamer van Koophandel (KVK) Basisprofiel API
  slug: kvk-nl-basisprofiel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kvk-nl/openapi/kvk-nl-basisprofiel-api-openapi.yml
- filename: kvk-nl-naamgeving-api-openapi.yml
  format: yaml
  label: Kamer van Koophandel (KVK) Naamgeving API
  slug: kvk-nl-naamgeving-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kvk-nl/openapi/kvk-nl-naamgeving-api-openapi.yml
- filename: kvk-nl-signaal-api-openapi.yml
  format: yaml
  label: Kamer van Koophandel (KVK) Signaal API
  slug: kvk-nl-signaal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kvk-nl/openapi/kvk-nl-signaal-api-openapi.yml
- filename: kvk-nl-vestigingsprofiel-api-openapi.yml
  format: yaml
  label: Kamer van Koophandel (KVK) Vestigingsprofiel API
  slug: kvk-nl-vestigingsprofiel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kvk-nl/openapi/kvk-nl-vestigingsprofiel-api-openapi.yml
- filename: kvk-nl-zoeken-api-openapi.yml
  format: yaml
  label: Kamer van Koophandel (KVK) Zoeken API
  slug: kvk-nl-zoeken-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kvk-nl/openapi/kvk-nl-zoeken-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issuewild ";"
  - 0 issue "quovadisglobal.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: kvk.nl
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Apr  2 23:59:59 2027 GMT
  host: www.kvk.nl
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  5 23:59:59 2027 GMT
  host: developers.kvk.nl
  hsts: true
  hsts_max_age: 157680000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 23:59:59 2027 GMT
  host: api.kvk.nl
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kamer van Koophandel (KVK) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kamer van Koophandel (KVK), probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Kamer van Koophandel (KVK)
provider_slug: kvk-nl
slug: kvk-nl-domain-security
source_filename: kvk-nl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kvk.nl\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.kvk.nl\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 157680000\n- host: api.kvk.nl\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: kvk.nl\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issuewild \";\"\n  - 0 issue \"quovadisglobal.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kvk-nl/security/kvk-nl-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Business Register
- Government
- Netherlands
- Company Data
- KYC
- Open Data
---
