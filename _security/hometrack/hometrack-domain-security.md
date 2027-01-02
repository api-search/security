---
api_specs:
- filename: hometrack-authentication-api-openapi.yml
  format: yaml
  label: Hometrack Authentication API
  slug: hometrack-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hometrack/openapi/hometrack-authentication-api-openapi.yml
- filename: hometrack-brands-api-openapi.yml
  format: yaml
  label: Hometrack Brands API
  slug: hometrack-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hometrack/openapi/hometrack-brands-api-openapi.yml
- filename: hometrack-broker-api-openapi.yml
  format: yaml
  label: Hometrack Broker API
  slug: hometrack-broker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hometrack/openapi/hometrack-broker-api-openapi.yml
- filename: hometrack-epc-hometrack-api-openapi.yml
  format: yaml
  label: Hometrack Epc Hometrack API
  slug: hometrack-epc-hometrack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hometrack/openapi/hometrack-epc-hometrack-api-openapi.yml
- filename: hometrack-flood-twinn-api-openapi.yml
  format: yaml
  label: Hometrack Flood Twinn API
  slug: hometrack-flood-twinn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hometrack/openapi/hometrack-flood-twinn-api-openapi.yml
- filename: hometrack-ground-coastalerosion-twinn-api-openapi.yml
  format: yaml
  label: Hometrack Ground Coastalerosion Twinn API
  slug: hometrack-ground-coastalerosion-twinn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hometrack/openapi/hometrack-ground-coastalerosion-twinn-api-openapi.yml
- filename: hometrack-ground-subsidence-twinn-api-openapi.yml
  format: yaml
  label: Hometrack Ground Subsidence Twinn API
  slug: hometrack-ground-subsidence-twinn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hometrack/openapi/hometrack-ground-subsidence-twinn-api-openapi.yml
- filename: hometrack-ground-terrafirma-api-openapi.yml
  format: yaml
  label: Hometrack Ground Terrafirma API
  slug: hometrack-ground-terrafirma-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hometrack/openapi/hometrack-ground-terrafirma-api-openapi.yml
- filename: hometrack-internal-api-openapi.yml
  format: yaml
  label: Hometrack Internal API
  slug: hometrack-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hometrack/openapi/hometrack-internal-api-openapi.yml
- filename: hometrack-licences-api-openapi.yml
  format: yaml
  label: Hometrack Licences API
  slug: hometrack-licences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hometrack/openapi/hometrack-licences-api-openapi.yml
- filename: hometrack-organisation-api-openapi.yml
  format: yaml
  label: Hometrack Organisation API
  slug: hometrack-organisation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hometrack/openapi/hometrack-organisation-api-openapi.yml
- filename: hometrack-partners-api-openapi.yml
  format: yaml
  label: Hometrack Partners API
  slug: hometrack-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hometrack/openapi/hometrack-partners-api-openapi.yml
- filename: hometrack-pvrplugin-api-openapi.yml
  format: yaml
  label: Hometrack Pvrplugin API
  slug: hometrack-pvrplugin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hometrack/openapi/hometrack-pvrplugin-api-openapi.yml
- filename: hometrack-reporting-api-openapi.yml
  format: yaml
  label: Hometrack Reporting API
  slug: hometrack-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hometrack/openapi/hometrack-reporting-api-openapi.yml
- filename: hometrack-status-api-openapi.yml
  format: yaml
  label: Hometrack Status API
  slug: hometrack-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hometrack/openapi/hometrack-status-api-openapi.yml
- filename: hometrack-trial-api-openapi.yml
  format: yaml
  label: Hometrack Trial API
  slug: hometrack-trial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hometrack/openapi/hometrack-trial-api-openapi.yml
- filename: hometrack-valuation-api-openapi.yml
  format: yaml
  label: Hometrack Valuation API
  slug: hometrack-valuation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hometrack/openapi/hometrack-valuation-api-openapi.yml
- filename: hometrack-zoopla-api-openapi.yml
  format: yaml
  label: Hometrack Zoopla API
  slug: hometrack-zoopla-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hometrack/openapi/hometrack-zoopla-api-openapi.yml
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
  domain: hometrack.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - dropbox
  - google
  - microsoft
  - miro
  - twilio
hosts:
- cert_expires: Mar  7 12:20:28 2027 GMT
  host: www.hometrack.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 26 23:59:59 2027 GMT
  host: developer.hometrack.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 25 23:59:59 2027 GMT
  host: api.hometrack.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Hometrack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hometrack, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Hometrack
provider_slug: hometrack
slug: hometrack-domain-security
source_filename: hometrack-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hometrack.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 12:20:28 2027 GMT\n  hsts: false\n- host: developer.hometrack.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 26 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.hometrack.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: hometrack.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - dropbox\n  - google\n  - microsoft\n  - miro\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hometrack/security/hometrack-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Real Estate
- United Kingdom
- PropTech
- Valuation
- AVM
- Mortgage
- Property Data
- Climate Risk
- Lending
- Surveying
---
