---
api_specs:
- filename: mode-account-api-openapi.yml
  format: yaml
  label: Mode Account API
  slug: mode-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mode/openapi/mode-account-api-openapi.yml
- filename: mode-audit-logs-api-openapi.yml
  format: yaml
  label: Mode Audit Logs API
  slug: mode-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mode/openapi/mode-audit-logs-api-openapi.yml
- filename: mode-data-sources-api-openapi.yml
  format: yaml
  label: Mode Data Sources API
  slug: mode-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mode/openapi/mode-data-sources-api-openapi.yml
- filename: mode-datasets-api-openapi.yml
  format: yaml
  label: Mode Datasets API
  slug: mode-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mode/openapi/mode-datasets-api-openapi.yml
- filename: mode-definitions-api-openapi.yml
  format: yaml
  label: Mode Definitions API
  slug: mode-definitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mode/openapi/mode-definitions-api-openapi.yml
- filename: mode-groups-api-openapi.yml
  format: yaml
  label: Mode Groups API
  slug: mode-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mode/openapi/mode-groups-api-openapi.yml
- filename: mode-invites-api-openapi.yml
  format: yaml
  label: Mode Invites API
  slug: mode-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mode/openapi/mode-invites-api-openapi.yml
- filename: mode-memberships-api-openapi.yml
  format: yaml
  label: Mode Memberships API
  slug: mode-memberships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mode/openapi/mode-memberships-api-openapi.yml
- filename: mode-reports-api-openapi.yml
  format: yaml
  label: Mode Reports API
  slug: mode-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mode/openapi/mode-reports-api-openapi.yml
- filename: mode-spaces-api-openapi.yml
  format: yaml
  label: Mode Spaces API
  slug: mode-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mode/openapi/mode-spaces-api-openapi.yml
- filename: mode-verify-api-openapi.yml
  format: yaml
  label: Mode Verify API
  slug: mode-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mode/openapi/mode-verify-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazon.com"
  - 0 issuewild "cloudflare.com"
  - 0 issuewild "digicert.com"
  - 0 issuewild "globalsign.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mode.com
  mta_sts: true
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - atlassian
  - google
  - microsoft
- bimi: false
  caa:
  - 0 issue "globalsign.com"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issuewild "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: modeanalytics.com
  mta_sts: true
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - atlassian
  - globalsign
  - google
  - microsoft
hosts:
- cert_expires: Jun 12 19:06:15 2027 GMT
  host: mode.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar 12 19:00:20 2027 GMT
  host: app.mode.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 12 19:06:15 2027 GMT
  host: modeanalytics.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Mode Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mode, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Mode
provider_slug: mode
slug: mode-domain-security
source_filename: mode-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mode.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 12 19:06:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.mode.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 19:00:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: modeanalytics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 12 19:06:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: mode.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"cloudflare.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - atlassian\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: modeanalytics.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - globalsign\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mode/security/mode-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Company
- Enterprise
- Business Intelligence
- Analytics
- Data
- Reporting
- Dashboards
- SQL
- Data Stack
---
