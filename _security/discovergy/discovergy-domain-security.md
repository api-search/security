---
api_specs:
- filename: discovergy-access-api-openapi.yml
  format: yaml
  label: inexogy Access API
  slug: discovergy-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discovergy/openapi/discovergy-access-api-openapi.yml
- filename: discovergy-calendar-api-openapi.yml
  format: yaml
  label: inexogy Calendar API
  slug: discovergy-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discovergy/openapi/discovergy-calendar-api-openapi.yml
- filename: discovergy-disaggregation-api-openapi.yml
  format: yaml
  label: inexogy Disaggregation API
  slug: discovergy-disaggregation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discovergy/openapi/discovergy-disaggregation-api-openapi.yml
- filename: discovergy-loadprofile-api-openapi.yml
  format: yaml
  label: inexogy Load Profile API
  slug: discovergy-loadprofile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discovergy/openapi/discovergy-loadprofile-api-openapi.yml
- filename: discovergy-metadata-api-openapi.yml
  format: yaml
  label: inexogy Metadata API
  slug: discovergy-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discovergy/openapi/discovergy-metadata-api-openapi.yml
- filename: discovergy-oauth1-api-openapi.yml
  format: yaml
  label: inexogy O Auth1 API
  slug: discovergy-oauth1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discovergy/openapi/discovergy-oauth1-api-openapi.yml
- filename: discovergy-readings-api-openapi.yml
  format: yaml
  label: inexogy Readings API
  slug: discovergy-readings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discovergy/openapi/discovergy-readings-api-openapi.yml
- filename: discovergy-virtual-api-openapi.yml
  format: yaml
  label: inexogy Virtual API
  slug: discovergy-virtual-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discovergy/openapi/discovergy-virtual-api-openapi.yml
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
  domain: inexogy.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Feb  9 17:09:20 2027 GMT
  host: www.inexogy.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 22:00:03 2027 GMT
  host: portal.inexogy.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 21:58:55 2027 GMT
  host: api.inexogy.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: inexogy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for inexogy, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: inexogy
provider_slug: discovergy
slug: discovergy-domain-security
source_filename: discovergy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.inexogy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 17:09:20 2027 GMT\n  hsts: false\n- host: portal.inexogy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 22:00:03 2027 GMT\n  hsts: false\n- host: api.inexogy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 21:58:55 2027 GMT\n  hsts: null\ndomains:\n- domain: inexogy.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/discovergy/security/discovergy-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Smart Metering
- Energy
- Data Platform
- Germany
---
