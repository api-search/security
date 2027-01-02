---
api_specs:
- filename: utrecht-admin-api-openapi.yml
  format: yaml
  label: Utrecht University Admin API
  slug: utrecht-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utrecht/openapi/utrecht-admin-api-openapi.yml
- filename: utrecht-browse-api-openapi.yml
  format: yaml
  label: Utrecht University Browse API
  slug: utrecht-browse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utrecht/openapi/utrecht-browse-api-openapi.yml
- filename: utrecht-data-access-token-api-openapi.yml
  format: yaml
  label: Utrecht University Data Access Token API
  slug: utrecht-data-access-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utrecht/openapi/utrecht-data-access-token-api-openapi.yml
- filename: utrecht-datarequest-api-openapi.yml
  format: yaml
  label: Utrecht University Datarequest API
  slug: utrecht-datarequest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utrecht/openapi/utrecht-datarequest-api-openapi.yml
- filename: utrecht-folder-api-openapi.yml
  format: yaml
  label: Utrecht University Folder API
  slug: utrecht-folder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utrecht/openapi/utrecht-folder-api-openapi.yml
- filename: utrecht-groups-api-openapi.yml
  format: yaml
  label: Utrecht University Groups API
  slug: utrecht-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utrecht/openapi/utrecht-groups-api-openapi.yml
- filename: utrecht-meta-api-openapi.yml
  format: yaml
  label: Utrecht University Meta API
  slug: utrecht-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utrecht/openapi/utrecht-meta-api-openapi.yml
- filename: utrecht-meta-form-api-openapi.yml
  format: yaml
  label: Utrecht University Meta Form API
  slug: utrecht-meta-form-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utrecht/openapi/utrecht-meta-form-api-openapi.yml
- filename: utrecht-notifications-api-openapi.yml
  format: yaml
  label: Utrecht University Notifications API
  slug: utrecht-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utrecht/openapi/utrecht-notifications-api-openapi.yml
- filename: utrecht-provenance-api-openapi.yml
  format: yaml
  label: Utrecht University Provenance API
  slug: utrecht-provenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utrecht/openapi/utrecht-provenance-api-openapi.yml
- filename: utrecht-publication-troubleshoot-api-openapi.yml
  format: yaml
  label: Utrecht University Publication Troubleshoot API
  slug: utrecht-publication-troubleshoot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utrecht/openapi/utrecht-publication-troubleshoot-api-openapi.yml
- filename: utrecht-research-api-openapi.yml
  format: yaml
  label: Utrecht University Research API
  slug: utrecht-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utrecht/openapi/utrecht-research-api-openapi.yml
- filename: utrecht-revisions-api-openapi.yml
  format: yaml
  label: Utrecht University Revisions API
  slug: utrecht-revisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utrecht/openapi/utrecht-revisions-api-openapi.yml
- filename: utrecht-schema-api-openapi.yml
  format: yaml
  label: Utrecht University Schema API
  slug: utrecht-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utrecht/openapi/utrecht-schema-api-openapi.yml
- filename: utrecht-schema-transformation-api-openapi.yml
  format: yaml
  label: Utrecht University Schema Transformation API
  slug: utrecht-schema-transformation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utrecht/openapi/utrecht-schema-transformation-api-openapi.yml
- filename: utrecht-settings-api-openapi.yml
  format: yaml
  label: Utrecht University Settings API
  slug: utrecht-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utrecht/openapi/utrecht-settings-api-openapi.yml
- filename: utrecht-stats-api-openapi.yml
  format: yaml
  label: Utrecht University Stats API
  slug: utrecht-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utrecht/openapi/utrecht-stats-api-openapi.yml
- filename: utrecht-vault-api-openapi.yml
  format: yaml
  label: Utrecht University Vault API
  slug: utrecht-vault-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utrecht/openapi/utrecht-vault-api-openapi.yml
- filename: utrecht-vault-archive-api-openapi.yml
  format: yaml
  label: Utrecht University Vault Archive API
  slug: utrecht-vault-archive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utrecht/openapi/utrecht-vault-archive-api-openapi.yml
- filename: utrecht-vault-deaccession-api-openapi.yml
  format: yaml
  label: Utrecht University Vault Deaccession API
  slug: utrecht-vault-deaccession-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utrecht/openapi/utrecht-vault-deaccession-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "harica.gr"
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:hostmaster@uu.nl"
  - 0 issuewild "harica.gr"
  - 0 issuewild "amazon.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: uu.nl
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - cisco
  - google
  - microsoft
hosts:
- cert_expires: Mar 12 20:54:40 2027 GMT
  host: www.uu.nl
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 23:03:10 2027 GMT
  host: dspace.library.uu.nl
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 25 14:55:56 2027 GMT
  host: portal.yoda.uu.nl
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
name: Utrecht University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Utrecht University, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Utrecht University
provider_slug: utrecht
slug: utrecht-domain-security
source_filename: utrecht-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.uu.nl\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 20:54:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dspace.library.uu.nl\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:03:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: portal.yoda.uu.nl\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 25 14:55:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: uu.nl\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"harica.gr\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:hostmaster@uu.nl\"\n  - 0 issuewild \"harica.gr\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  -\
  \ adobe\n  - apple\n  - atlassian\n  - cisco\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/utrecht/security/utrecht-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Education
- Higher Education
- University
- Netherlands
- Europe
- Research Data
- Research Data Management
- Institutional Repository
- Identity Federation
- OAI-PMH
- Open Access
- Open Science
- Library
- Open Source
---
