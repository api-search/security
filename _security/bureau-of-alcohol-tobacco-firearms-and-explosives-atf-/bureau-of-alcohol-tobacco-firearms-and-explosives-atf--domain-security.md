---
api_specs:
- filename: bureau-of-alcohol-tobacco-firearms-and-explosives-atf--diffs-api-openapi.yml
  format: yaml
  label: Bureau of Alcohol, Tobacco, Firearms and Explosives (ATF) Diffs API
  slug: bureau-of-alcohol-tobacco-firearms-and-explosives-atf--diffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bureau-of-alcohol-tobacco-firearms-and-explosives-atf-/openapi/bureau-of-alcohol-tobacco-firearms-and-explosives-atf--diffs-api-openapi.yml
- filename: bureau-of-alcohol-tobacco-firearms-and-explosives-atf--notices-api-openapi.yml
  format: yaml
  label: Bureau of Alcohol, Tobacco, Firearms and Explosives (ATF) Notices API
  slug: bureau-of-alcohol-tobacco-firearms-and-explosives-atf--notices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bureau-of-alcohol-tobacco-firearms-and-explosives-atf-/openapi/bureau-of-alcohol-tobacco-firearms-and-explosives-atf--notices-api-openapi.yml
- filename: bureau-of-alcohol-tobacco-firearms-and-explosives-atf--regulations-api-openapi.yml
  format: yaml
  label: Bureau of Alcohol, Tobacco, Firearms and Explosives (ATF) Regulations API
  slug: bureau-of-alcohol-tobacco-firearms-and-explosives-atf--regulations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bureau-of-alcohol-tobacco-firearms-and-explosives-atf-/openapi/bureau-of-alcohol-tobacco-firearms-and-explosives-atf--regulations-api-openapi.yml
- filename: bureau-of-alcohol-tobacco-firearms-and-explosives-atf--search-api-openapi.yml
  format: yaml
  label: Bureau of Alcohol, Tobacco, Firearms and Explosives (ATF) Search API
  slug: bureau-of-alcohol-tobacco-firearms-and-explosives-atf--search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bureau-of-alcohol-tobacco-firearms-and-explosives-atf-/openapi/bureau-of-alcohol-tobacco-firearms-and-explosives-atf--search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: atf.gov
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - microsoft
- bimi: false
  caa:
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "awstrust.com"
  - 0 issuewild "digicert.com"
  - 0 iodef "mailto:vkeymaster@esri.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: arcgis.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Jun 25 23:59:59 2027 GMT
  host: www.atf.gov
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 31 23:59:59 2027 GMT
  host: opendata-atf-geoplatform.hub.arcgis.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 22 23:59:59 2027 GMT
  host: services6.arcgis.com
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
name: Bureau of Alcohol, Tobacco, Firearms and Explosives (ATF) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bureau of Alcohol, Tobacco, Firearms and Explosives (ATF), probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Bureau of Alcohol, Tobacco, Firearms and Explosives (ATF)
provider_slug: bureau-of-alcohol-tobacco-firearms-and-explosives-atf-
slug: bureau-of-alcohol-tobacco-firearms-and-explosives-atf--domain-security
source_filename: bureau-of-alcohol-tobacco-firearms-and-explosives-atf--domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.atf.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 25 23:59:59 2027 GMT\n  hsts: null\n- host: opendata-atf-geoplatform.hub.arcgis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 31 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: services6.arcgis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 22 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: atf.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n- domain: arcgis.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"awstrust.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 iodef \"mailto:vkeymaster@esri.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bureau-of-alcohol-tobacco-firearms-and-explosives-atf-/security/bureau-of-alcohol-tobacco-firearms-and-explosives-atf--domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Alcohol
- Explosives
- Federal Government
- Firearms
- Geospatial
- Law Enforcement
- Open Data
- Public Safety
- Regulations
- Tobacco
---
