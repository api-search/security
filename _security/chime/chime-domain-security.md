---
api_specs:
- filename: chime-authentication-api-openapi.yml
  format: yaml
  label: Chime Authentication API
  slug: chime-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chime/openapi/chime-authentication-api-openapi.yml
- filename: chime-statements-api-openapi.yml
  format: yaml
  label: Chime Statements API
  slug: chime-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chime/openapi/chime-statements-api-openapi.yml
- filename: chime-transactions-api-openapi.yml
  format: yaml
  label: Chime Transactions API
  slug: chime-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chime/openapi/chime-transactions-api-openapi.yml
- filename: chime-users-api-openapi.yml
  format: yaml
  label: Chime Users API
  slug: chime-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chime/openapi/chime-users-api-openapi.yml
- filename: chime-oauth-api-openapi.yml
  format: yaml
  label: Chime O Auth API
  slug: chime-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chime/openapi/chime-oauth-api-openapi.yml
description: ''
domains:
- caa:
  - 0 iodef "mailto:security@chime.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: chime.com
  spf: true
- caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: chimebank.com
  spf: true
hosts:
- cert_expires: Jan 21 17:00:08 2027 GMT
  host: www.chime.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 23 23:21:30 2027 GMT
  host: developer.chime.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  7 21:18:07 2027 GMT
  host: api.chimebank.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Chime Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Chime, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Chime
provider_slug: chime
slug: chime-domain-security
source_filename: chime-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.chime.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 17:00:08 2027 GMT\n  hsts: null\n- host: developer.chime.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 23:21:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.chimebank.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 21:18:07 2027 GMT\n  hsts: null\ndomains:\n- domain: chime.com\n  dnssec: false\n  caa:\n  - 0 iodef \"mailto:security@chime.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n- domain: chimebank.com\n  dnssec: false\n  caa:\n  - 0 issue \"comodoca.com\"\
  \n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chime/security/chime-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fintech
- Neobank
- Banking
- Checking Accounts
- Savings Accounts
- Early Paycheck Access
- Credit Building
- Peer-to-Peer Payments
- Consumer Banking
- Consumer Finance
---
