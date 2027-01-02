---
api_specs:
- filename: natural-resources-conservation-service-query-api-openapi.yml
  format: yaml
  label: Natural Resources Conservation Service Query API
  slug: natural-resources-conservation-service-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natural-resources-conservation-service/openapi/natural-resources-conservation-service-query-api-openapi.yml
- filename: natural-resources-conservation-service-soap-api-openapi.yml
  format: yaml
  label: Natural Resources Conservation Service SOAP API
  slug: natural-resources-conservation-service-soap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natural-resources-conservation-service/openapi/natural-resources-conservation-service-soap-api-openapi.yml
- filename: natural-resources-conservation-service-spatial-api-openapi.yml
  format: yaml
  label: Natural Resources Conservation Service Spatial API
  slug: natural-resources-conservation-service-spatial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natural-resources-conservation-service/openapi/natural-resources-conservation-service-spatial-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "digicert.com"
  - 0 iodef "mailto:icam_as_notify@ocio.usda.gov"
  - 0 issue "identrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: usda.gov
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Mar 13 23:59:59 2027 GMT
  host: www.nrcs.usda.gov
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 20 23:59:59 2027 GMT
  host: sdmdataaccess.nrcs.usda.gov
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan 20 23:59:59 2027 GMT
  host: sdmdataaccess.sc.egov.usda.gov
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Natural Resources Conservation Service Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Natural Resources Conservation Service, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Natural Resources Conservation Service
provider_slug: natural-resources-conservation-service
slug: natural-resources-conservation-service-domain-security
source_filename: natural-resources-conservation-service-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nrcs.usda.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 23:59:59 2027 GMT\n  hsts: null\n- host: sdmdataaccess.nrcs.usda.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 20 23:59:59 2027 GMT\n  hsts: false\n- host: sdmdataaccess.sc.egov.usda.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 20 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: usda.gov\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com\"\n  - 0 iodef \"mailto:icam_as_notify@ocio.usda.gov\"\n  - 0 issue \"identrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - apple\n  - atlassian\n  - docusign\n\
  \  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/natural-resources-conservation-service/security/natural-resources-conservation-service-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Federal Government
- Agriculture
- Conservation
- Soil
- Natural Resources
---
