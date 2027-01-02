---
api_specs:
- filename: georgiacivicdata-org-datasets-api-openapi.yml
  format: yaml
  label: Georgia Civic Data Datasets API
  slug: georgiacivicdata-org-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiacivicdata-org/openapi/georgiacivicdata-org-datasets-api-openapi.yml
- filename: georgiacivicdata-org-datatalk-api-openapi.yml
  format: yaml
  label: Georgia Civic Data Datatalk API
  slug: georgiacivicdata-org-datatalk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiacivicdata-org/openapi/georgiacivicdata-org-datatalk-api-openapi.yml
- filename: georgiacivicdata-org-dimensions-api-openapi.yml
  format: yaml
  label: Georgia Civic Data Dimensions API
  slug: georgiacivicdata-org-dimensions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiacivicdata-org/openapi/georgiacivicdata-org-dimensions-api-openapi.yml
- filename: georgiacivicdata-org-discovery-api-openapi.yml
  format: yaml
  label: Georgia Civic Data Discovery API
  slug: georgiacivicdata-org-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiacivicdata-org/openapi/georgiacivicdata-org-discovery-api-openapi.yml
- filename: georgiacivicdata-org-geometry-api-openapi.yml
  format: yaml
  label: Georgia Civic Data Geometry API
  slug: georgiacivicdata-org-geometry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiacivicdata-org/openapi/georgiacivicdata-org-geometry-api-openapi.yml
- filename: georgiacivicdata-org-locate-api-openapi.yml
  format: yaml
  label: Georgia Civic Data Locate API
  slug: georgiacivicdata-org-locate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiacivicdata-org/openapi/georgiacivicdata-org-locate-api-openapi.yml
- filename: georgiacivicdata-org-meta-api-openapi.yml
  format: yaml
  label: Georgia Civic Data Meta API
  slug: georgiacivicdata-org-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiacivicdata-org/openapi/georgiacivicdata-org-meta-api-openapi.yml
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
  domain: georgiacivicdata.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: true
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: railway.app
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - docusign
  - google
  - postman
hosts:
- cert_expires: Jan 26 02:59:04 2027 GMT
  host: georgiacivicdata.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 03:01:42 2027 GMT
  host: georgia-civic-data-production.up.railway.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Georgia Civic Data Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Georgia Civic Data, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Georgia Civic Data
provider_slug: georgiacivicdata-org
slug: georgiacivicdata-org-domain-security
source_filename: georgiacivicdata-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: georgiacivicdata.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 02:59:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: georgia-civic-data-production.up.railway.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 03:01:42 2027 GMT\n  hsts: null\ndomains:\n- domain: georgiacivicdata.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: railway.app\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\
  \n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - docusign\n  - google\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/georgiacivicdata-org/security/georgiacivicdata-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data
- Public Data
- Georgia
- MCP
---
