---
api_specs:
- filename: gopuff-availability-api-openapi.yml
  format: yaml
  label: Gopuff Availability API
  slug: gopuff-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gopuff/openapi/gopuff-availability-api-openapi.yml
- filename: gopuff-orders-api-openapi.yml
  format: yaml
  label: Gopuff Orders API
  slug: gopuff-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gopuff/openapi/gopuff-orders-api-openapi.yml
- filename: gopuff-rates-api-openapi.yml
  format: yaml
  label: Gopuff Rates API
  slug: gopuff-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gopuff/openapi/gopuff-rates-api-openapi.yml
- filename: gopuff-shops-api-openapi.yml
  format: yaml
  label: Gopuff Shops API
  slug: gopuff-shops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gopuff/openapi/gopuff-shops-api-openapi.yml
- filename: gopuff-zones-api-openapi.yml
  format: yaml
  label: Gopuff Zones API
  slug: gopuff-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gopuff/openapi/gopuff-zones-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "pki.goog"
  - 0 issuewild "pki.goog"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "godaddy.com"
  - 0 issuewild "amazontrust.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gopuff.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Feb 22 18:25:57 2027 GMT
  host: www.gopuff.com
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
- cert_expires: Mar  8 21:02:33 2027 GMT
  host: poweredby.gopuff.com
  hsts: true
  hsts_max_age: 7889238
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
- cert_expires: Feb 17 03:17:25 2027 GMT
  host: fulfillment-api-eus.partners.gopuff.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Gopuff Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gopuff, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Gopuff
provider_slug: gopuff
slug: gopuff-domain-security
source_filename: gopuff-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gopuff.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 18:25:57 2027 GMT\n  hsts: null\n- host: poweredby.gopuff.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 21:02:33 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\n- host: fulfillment-api-eus.partners.gopuff.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 03:17:25 2027 GMT\n  hsts: false\ndomains:\n- domain: gopuff.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  -\
  \ 0 issue \"pki.goog\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"godaddy.com\"\n  - 0 issuewild \"amazontrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gopuff/security/gopuff-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Quick Commerce
- Instant Delivery
- Last Mile Delivery
- Grocery
- Fulfillment
- Retail
- Logistics
---
