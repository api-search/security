---
api_specs:
- filename: labvantage-containers-api-openapi.yml
  format: yaml
  label: LabVantage Solutions Containers API
  slug: labvantage-containers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/labvantage/openapi/labvantage-containers-api-openapi.yml
- filename: labvantage-instruments-api-openapi.yml
  format: yaml
  label: LabVantage Solutions Instruments API
  slug: labvantage-instruments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/labvantage/openapi/labvantage-instruments-api-openapi.yml
- filename: labvantage-results-api-openapi.yml
  format: yaml
  label: LabVantage Solutions Results API
  slug: labvantage-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/labvantage/openapi/labvantage-results-api-openapi.yml
- filename: labvantage-samples-api-openapi.yml
  format: yaml
  label: LabVantage Solutions Samples API
  slug: labvantage-samples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/labvantage/openapi/labvantage-samples-api-openapi.yml
- filename: labvantage-tests-api-openapi.yml
  format: yaml
  label: LabVantage Solutions Tests API
  slug: labvantage-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/labvantage/openapi/labvantage-tests-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: labvantage.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - twilio
hosts:
- cert_expires: Apr 30 23:59:59 2027 GMT
  host: labvantage.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 30 23:59:59 2027 GMT
  host: www.labvantage.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: LabVantage Solutions Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LabVantage Solutions, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: LabVantage Solutions
provider_slug: labvantage
slug: labvantage-domain-security
source_filename: labvantage-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: labvantage.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 30 23:59:59 2027 GMT\n  hsts: null\n- host: www.labvantage.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 30 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: labvantage.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/labvantage/security/labvantage-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Pharma
- Laboratory
- LIMS
- Quality
- GxP
---
