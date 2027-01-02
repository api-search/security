---
api_specs:
- filename: turvo-accounts-api-openapi.yml
  format: yaml
  label: Turvo Accounts API
  slug: turvo-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turvo/openapi/turvo-accounts-api-openapi.yml
- filename: turvo-authentication-api-openapi.yml
  format: yaml
  label: Turvo Authentication API
  slug: turvo-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turvo/openapi/turvo-authentication-api-openapi.yml
- filename: turvo-carriers-api-openapi.yml
  format: yaml
  label: Turvo Carriers API
  slug: turvo-carriers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turvo/openapi/turvo-carriers-api-openapi.yml
- filename: turvo-locations-api-openapi.yml
  format: yaml
  label: Turvo Locations API
  slug: turvo-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turvo/openapi/turvo-locations-api-openapi.yml
- filename: turvo-orders-api-openapi.yml
  format: yaml
  label: Turvo Orders API
  slug: turvo-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turvo/openapi/turvo-orders-api-openapi.yml
- filename: turvo-shipments-api-openapi.yml
  format: yaml
  label: Turvo Shipments API
  slug: turvo-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turvo/openapi/turvo-shipments-api-openapi.yml
- filename: turvo-tracking-api-openapi.yml
  format: yaml
  label: Turvo Tracking API
  slug: turvo-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turvo/openapi/turvo-tracking-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "awstrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "awstrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: turvo.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Jan 25 14:16:59 2027 GMT
  host: turvo.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: help.turvo.com
  https: false
  https_record:
    present: false
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: publicapi.turvo.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Turvo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Turvo, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Turvo
provider_slug: turvo
slug: turvo-domain-security
source_filename: turvo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: turvo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 14:16:59 2027 GMT\n  hsts: false\n- host: help.turvo.com\n  https_record:\n    present: false\n  https: false\n- host: publicapi.turvo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: turvo.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"awstrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi:\
  \ true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/turvo/security/turvo-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Logistics
- Transportation Management System
- TMS
- Supply Chain
- Freight
- Shipments
- Carrier
---
