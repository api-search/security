---
api_specs:
- filename: zuegle-com-admin-api-openapi.yml
  format: yaml
  label: Zügle Admin API
  slug: zuegle-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuegle-com/openapi/zuegle-com-admin-api-openapi.yml
- filename: zuegle-com-ads-api-openapi.yml
  format: yaml
  label: Zügle Ads API
  slug: zuegle-com-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuegle-com/openapi/zuegle-com-ads-api-openapi.yml
- filename: zuegle-com-auth-api-openapi.yml
  format: yaml
  label: Zügle Auth API
  slug: zuegle-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuegle-com/openapi/zuegle-com-auth-api-openapi.yml
- filename: zuegle-com-experiences-api-openapi.yml
  format: yaml
  label: Zügle Experiences API
  slug: zuegle-com-experiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuegle-com/openapi/zuegle-com-experiences-api-openapi.yml
- filename: zuegle-com-listings-api-openapi.yml
  format: yaml
  label: Zügle Listings API
  slug: zuegle-com-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuegle-com/openapi/zuegle-com-listings-api-openapi.yml
- filename: zuegle-com-municipalities-api-openapi.yml
  format: yaml
  label: Zügle Municipalities API
  slug: zuegle-com-municipalities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuegle-com/openapi/zuegle-com-municipalities-api-openapi.yml
- filename: zuegle-com-org-api-openapi.yml
  format: yaml
  label: Zügle Org API
  slug: zuegle-com-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuegle-com/openapi/zuegle-com-org-api-openapi.yml
- filename: zuegle-com-privacy-api-openapi.yml
  format: yaml
  label: Zügle Privacy API
  slug: zuegle-com-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuegle-com/openapi/zuegle-com-privacy-api-openapi.yml
- filename: zuegle-com-system-api-openapi.yml
  format: yaml
  label: Zügle System API
  slug: zuegle-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuegle-com/openapi/zuegle-com-system-api-openapi.yml
- filename: zuegle-com-tax-api-openapi.yml
  format: yaml
  label: Zügle Tax API
  slug: zuegle-com-tax-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuegle-com/openapi/zuegle-com-tax-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zuegle.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "letsencrypt.org;validationmethods=dns-01"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ts.net
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 11 09:02:44 2027 GMT
  host: zuegle.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: zugle-vps.barbel-char.ts.net
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Zügle Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zügle, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Zügle
provider_slug: zuegle-com
slug: zuegle-com-domain-security
source_filename: zuegle-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zuegle.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 09:02:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: zugle-vps.barbel-char.ts.net\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: zuegle.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: ts.net\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"letsencrypt.org\"\
  \n  - 0 issuewild \"letsencrypt.org;validationmethods=dns-01\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zuegle-com/security/zuegle-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Real Estate
- Finance
- Relocation
- Swiss
---
