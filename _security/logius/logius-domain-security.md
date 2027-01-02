---
api_specs:
- filename: logius-announce-api-openapi.yml
  format: yaml
  label: Logius Announce API
  slug: logius-announce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logius/openapi/logius-announce-api-openapi.yml
- filename: logius-contracts-api-openapi.yml
  format: yaml
  label: Logius Contracts API
  slug: logius-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logius/openapi/logius-contracts-api-openapi.yml
- filename: logius-domains-api-openapi.yml
  format: yaml
  label: Logius Domains API
  slug: logius-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logius/openapi/logius-domains-api-openapi.yml
- filename: logius-events-api-openapi.yml
  format: yaml
  label: Logius Events API
  slug: logius-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logius/openapi/logius-events-api-openapi.yml
- filename: logius-manager-api-openapi.yml
  format: yaml
  label: Logius Manager API
  slug: logius-manager-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logius/openapi/logius-manager-api-openapi.yml
- filename: logius-peers-api-openapi.yml
  format: yaml
  label: Logius Peers API
  slug: logius-peers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logius/openapi/logius-peers-api-openapi.yml
- filename: logius-services-api-openapi.yml
  format: yaml
  label: Logius Services API
  slug: logius-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logius/openapi/logius-services-api-openapi.yml
- filename: logius-subscriptions-api-openapi.yml
  format: yaml
  label: Logius Subscriptions API
  slug: logius-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logius/openapi/logius-subscriptions-api-openapi.yml
- filename: logius-terugmelding-api-openapi.yml
  format: yaml
  label: Logius Terugmelding API
  slug: logius-terugmelding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logius/openapi/logius-terugmelding-api-openapi.yml
- filename: logius-terugmeldingstatus-api-openapi.yml
  format: yaml
  label: Logius Terugmelding Status API
  slug: logius-terugmeldingstatus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logius/openapi/logius-terugmeldingstatus-api-openapi.yml
- filename: logius-token-api-openapi.yml
  format: yaml
  label: Logius Token API
  slug: logius-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logius/openapi/logius-token-api-openapi.yml
- filename: logius-well-known-api-openapi.yml
  format: yaml
  label: Logius .well Known API
  slug: logius-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logius/openapi/logius-well-known-api-openapi.yml
- filename: logius-heartbeat-api-openapi.yml
  format: yaml
  label: Logius Heartbeat API
  slug: logius-heartbeat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logius/openapi/logius-heartbeat-api-openapi.yml
- filename: logius-laatstewijziging-api-openapi.yml
  format: yaml
  label: Logius Laatste Wijziging API
  slug: logius-laatstewijziging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logius/openapi/logius-laatstewijziging-api-openapi.yml
- filename: logius-openapi-api-openapi.yml
  format: yaml
  label: Logius OpenAPI API
  slug: logius-openapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logius/openapi/logius-openapi-api-openapi.yml
- filename: logius-openapi-json-api-openapi.yml
  format: yaml
  label: Logius Openapi.json API
  slug: logius-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logius/openapi/logius-openapi-json-api-openapi.yml
- filename: logius-organisaties-api-openapi.yml
  format: yaml
  label: Logius Organisaties API
  slug: logius-organisaties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logius/openapi/logius-organisaties-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "certsign.ro"
  - 0 issue "quovadisglobal.com"
  - 0 issuewild ";"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  - 0 issue "kpn.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: logius.nl
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - cisco
  - microsoft
  - miro
- bimi: false
  caa:
  - 0 issue "certsign.ro"
  - 0 issuewild ";"
  - 0 issue "kpn.com"
  - 0 issue "digicert.com"
  - 0 issue "sectigo.com"
  - 0 issue "quovadisglobal.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: procesinfrastructuur.nl
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr  6 18:31:23 2027 GMT
  host: www.logius.nl
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: dgp.procesinfrastructuur.nl
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self-signed certificate in certificate chain (_ssl.c:1130)'
- cert_expires: Jan 21 23:59:59 2027 GMT
  host: oinregister.logius.nl
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Logius Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Logius, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Logius
provider_slug: logius
slug: logius-domain-security
source_filename: logius-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.logius.nl\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  6 18:31:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: dgp.procesinfrastructuur.nl\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self-signed certificate\n    in certificate chain (_ssl.c:1130)'\n  hsts: null\n- host: oinregister.logius.nl\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: logius.nl\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"certsign.ro\"\n  - 0 issue \"quovadisglobal.com\"\n  - 0 issuewild \";\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"kpn.com\"\n  spf:\
  \ true\n  spf_all: ~all\n  txt_verifications:\n  - cisco\n  - microsoft\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: procesinfrastructuur.nl\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"certsign.ro\"\n  - 0 issuewild \";\"\n  - 0 issue \"kpn.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"quovadisglobal.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/logius/security/logius-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Government
- Netherlands
- API Standards
- API Design Rules
- Digital Identity
- Data Exchange
- Public Sector
---
