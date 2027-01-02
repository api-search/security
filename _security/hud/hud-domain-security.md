---
api_specs:
- filename: hud-chas-api-openapi.yml
  format: yaml
  label: HUD - US Department of Housing and Urban Development CHAS API
  slug: hud-chas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hud/openapi/hud-chas-api-openapi.yml
- filename: hud-fair-market-rents-api-openapi.yml
  format: yaml
  label: HUD - US Department of Housing and Urban Development Fair Market Rents API
  slug: hud-fair-market-rents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hud/openapi/hud-fair-market-rents-api-openapi.yml
- filename: hud-housing-counseling-api-openapi.yml
  format: yaml
  label: HUD - US Department of Housing and Urban Development Housing Counseling API
  slug: hud-housing-counseling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hud/openapi/hud-housing-counseling-api-openapi.yml
- filename: hud-income-limits-api-openapi.yml
  format: yaml
  label: HUD - US Department of Housing and Urban Development Income Limits API
  slug: hud-income-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hud/openapi/hud-income-limits-api-openapi.yml
- filename: hud-zip-code-crosswalk-api-openapi.yml
  format: yaml
  label: HUD - US Department of Housing and Urban Development ZIP Code Crosswalk API
  slug: hud-zip-code-crosswalk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hud/openapi/hud-zip-code-crosswalk-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issuewild "digicert.com"
  - 0 issuewild "letsencrypt.org"
  - 0 iodef "mailto:admin@hud.gov"
  - 0 issue "digicert.com"
  - 0 issue "godaddy.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: hud.gov
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - docusign
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: huduser.gov
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 22 08:29:59 2027 GMT
  host: www.hud.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 00:37:34 2027 GMT
  host: www.huduser.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan  1 23:59:59 2027 GMT
  host: data.hud.gov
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
name: HUD - US Department of Housing and Urban Development Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HUD - US Department of Housing and Urban Development, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: HUD - US Department of Housing and Urban Development
provider_slug: hud
slug: hud-domain-security
source_filename: hud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hud.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 08:29:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.huduser.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 00:37:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: data.hud.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: hud.gov\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 iodef \"mailto:admin@hud.gov\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"godaddy.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  -\
  \ adobe\n  - docusign\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: huduser.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hud/security/hud-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Housing
- Government
- Fair Market Rent
- Mortgage
- Community Development
- Public Housing
- Section 8
- Income Limits
- AFFH
- ArcGIS
- Equal Opportunity
- Fair Housing
- Federal Government
- Geospatial
- HUD
- Open Data
---
