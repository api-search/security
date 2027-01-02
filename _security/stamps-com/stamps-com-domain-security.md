---
api_specs:
- filename: stamps-com-account-api-openapi.yml
  format: yaml
  label: Stamps.com Account API
  slug: stamps-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stamps-com/openapi/stamps-com-account-api-openapi.yml
- filename: stamps-com-addresses-api-openapi.yml
  format: yaml
  label: Stamps.com Addresses API
  slug: stamps-com-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stamps-com/openapi/stamps-com-addresses-api-openapi.yml
- filename: stamps-com-balance-api-openapi.yml
  format: yaml
  label: Stamps.com Balance API
  slug: stamps-com-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stamps-com/openapi/stamps-com-balance-api-openapi.yml
- filename: stamps-com-labels-api-openapi.yml
  format: yaml
  label: Stamps.com Labels API
  slug: stamps-com-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stamps-com/openapi/stamps-com-labels-api-openapi.yml
- filename: stamps-com-stamps-com-api-api-openapi.yml
  format: yaml
  label: Stamps.com Stamps.com API
  slug: stamps-com-stamps-com-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stamps-com/openapi/stamps-com-stamps-com-api-api-openapi.yml
- filename: stamps-com-tracking-api-openapi.yml
  format: yaml
  label: Stamps.com Tracking API
  slug: stamps-com-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stamps-com/openapi/stamps-com-tracking-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: stamps.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - docusign
  - globalsign
  - google
  - microsoft
  - slack
  - twilio
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: stampsendicia.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  9 03:17:10 2027 GMT
  host: www.stamps.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 04:12:28 2027 GMT
  host: developer.stamps.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 20 00:19:18 2027 GMT
  host: api.stampsendicia.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Stamps.com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stamps.com, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Stamps.com
provider_slug: stamps-com
slug: stamps-com-domain-security
source_filename: stamps-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.stamps.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 03:17:10 2027 GMT\n  hsts: null\n- host: developer.stamps.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 04:12:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.stampsendicia.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 20 00:19:18 2027 GMT\n  hsts: null\ndomains:\n- domain: stamps.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - docusign\n  - globalsign\n  - google\n  - microsoft\n  - slack\n  - twilio\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n  \
  \  checked: '2026-12-17'\n    published: false\n- domain: stampsendicia.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stamps-com/security/stamps-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Shipping
- E-Commerce
- Logistics
---
