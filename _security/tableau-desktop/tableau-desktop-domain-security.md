---
api_specs:
- filename: tableau-desktop-authentication-api-openapi.yml
  format: yaml
  label: Tableau Desktop Authentication API
  slug: tableau-desktop-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tableau-desktop/openapi/tableau-desktop-authentication-api-openapi.yml
- filename: tableau-desktop-data-sources-api-openapi.yml
  format: yaml
  label: Tableau Desktop Data Sources API
  slug: tableau-desktop-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tableau-desktop/openapi/tableau-desktop-data-sources-api-openapi.yml
- filename: tableau-desktop-projects-api-openapi.yml
  format: yaml
  label: Tableau Desktop Projects API
  slug: tableau-desktop-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tableau-desktop/openapi/tableau-desktop-projects-api-openapi.yml
- filename: tableau-desktop-server-api-openapi.yml
  format: yaml
  label: Tableau Desktop Server API
  slug: tableau-desktop-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tableau-desktop/openapi/tableau-desktop-server-api-openapi.yml
- filename: tableau-desktop-sites-api-openapi.yml
  format: yaml
  label: Tableau Desktop Sites API
  slug: tableau-desktop-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tableau-desktop/openapi/tableau-desktop-sites-api-openapi.yml
- filename: tableau-desktop-users-api-openapi.yml
  format: yaml
  label: Tableau Desktop Users API
  slug: tableau-desktop-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tableau-desktop/openapi/tableau-desktop-users-api-openapi.yml
- filename: tableau-desktop-workbooks-api-openapi.yml
  format: yaml
  label: Tableau Desktop Workbooks API
  slug: tableau-desktop-workbooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tableau-desktop/openapi/tableau-desktop-workbooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tableau.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - atlassian
  - cisco
  - dropbox
  - google
  - microsoft
hosts:
- cert_expires: Feb  6 22:17:54 2027 GMT
  host: tableau.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  1 23:59:59 2027 GMT
  host: www.tableau.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 17 12:25:27 2027 GMT
  host: help.tableau.com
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
name: Tableau Desktop Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tableau Desktop, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tableau Desktop
provider_slug: tableau-desktop
slug: tableau-desktop-domain-security
source_filename: tableau-desktop-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tableau.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 22:17:54 2027 GMT\n  hsts: null\n- host: www.tableau.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  1 23:59:59 2027 GMT\n  hsts: null\n- host: help.tableau.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 17 12:25:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: tableau.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - atlassian\n  - cisco\n  - dropbox\n  - google\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tableau-desktop/security/tableau-desktop-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Analytics
- Business Intelligence
- Data Visualization
- Desktop Application
---
