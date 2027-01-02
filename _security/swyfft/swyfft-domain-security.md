---
api_specs:
- filename: swyfft-address-api-openapi.yml
  format: yaml
  label: Swyfft Address API
  slug: swyfft-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swyfft/openapi/swyfft-address-api-openapi.yml
- filename: swyfft-addresses-api-openapi.yml
  format: yaml
  label: Swyfft Addresses API
  slug: swyfft-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swyfft/openapi/swyfft-addresses-api-openapi.yml
- filename: swyfft-partnerapi-api-openapi.yml
  format: yaml
  label: Swyfft Partnerapi API
  slug: swyfft-partnerapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swyfft/openapi/swyfft-partnerapi-api-openapi.yml
- filename: swyfft-partnerapiv2capabilities-api-openapi.yml
  format: yaml
  label: Swyfft Partner API V2Capabilities API
  slug: swyfft-partnerapiv2capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swyfft/openapi/swyfft-partnerapiv2capabilities-api-openapi.yml
- filename: swyfft-partnerapiv2quotegroups-api-openapi.yml
  format: yaml
  label: Swyfft Partner API V2Quote Groups API
  slug: swyfft-partnerapiv2quotegroups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swyfft/openapi/swyfft-partnerapiv2quotegroups-api-openapi.yml
- filename: swyfft-partnerapiv2status-api-openapi.yml
  format: yaml
  label: Swyfft Partner API V2Status API
  slug: swyfft-partnerapiv2status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swyfft/openapi/swyfft-partnerapiv2status-api-openapi.yml
- filename: swyfft-quote-api-openapi.yml
  format: yaml
  label: Swyfft Quote API
  slug: swyfft-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swyfft/openapi/swyfft-quote-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: swyfft.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - openai
  - slack
hosts:
- cert_expires: Mar  5 18:46:51 2027 GMT
  host: swyfft.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 15 15:37:15 2027 GMT
  host: api.swyfft.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 14 00:09:56 2027 GMT
  host: beta.swyfft.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Swyfft Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Swyfft, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Swyfft
provider_slug: swyfft
slug: swyfft-domain-security
source_filename: swyfft-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: swyfft.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 18:46:51 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: api.swyfft.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 15:37:15 2027 GMT\n  hsts: false\n- host: beta.swyfft.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 00:09:56 2027 GMT\n  hsts: null\ndomains:\n- domain: swyfft.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\
  \n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - openai\n  - slack\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/swyfft/security/swyfft-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Insurance
- Homeowners
- Big Data
- Analytics
- Platform
- Company
- Insurtech
- Quotes
---
