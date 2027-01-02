---
api_specs:
- filename: bureau-of-consular-affairs-datastore-api-openapi.yml
  format: yaml
  label: Bureau of Consular Affairs Datastore API
  slug: bureau-of-consular-affairs-datastore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bureau-of-consular-affairs/openapi/bureau-of-consular-affairs-datastore-api-openapi.yml
- filename: bureau-of-consular-affairs-discovery-api-openapi.yml
  format: yaml
  label: Bureau of Consular Affairs Discovery API
  slug: bureau-of-consular-affairs-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bureau-of-consular-affairs/openapi/bureau-of-consular-affairs-discovery-api-openapi.yml
- filename: bureau-of-consular-affairs-write-api-openapi.yml
  format: yaml
  label: Bureau of Consular Affairs Write API
  slug: bureau-of-consular-affairs-write-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bureau-of-consular-affairs/openapi/bureau-of-consular-affairs-write-api-openapi.yml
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
  domain: state.gov
  mta_sts: false
  mx: 1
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
  - facebook
  - google
- bimi: false
  caa:
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "amazontrust.com"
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
- cert_expires: Mar 13 12:37:31 2027 GMT
  host: travel.state.gov
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 14:02:06 2027 GMT
  host: cadatacatalog.state.gov
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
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
name: Bureau of Consular Affairs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bureau of Consular Affairs, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Bureau of Consular Affairs
provider_slug: bureau-of-consular-affairs
slug: bureau-of-consular-affairs-domain-security
source_filename: bureau-of-consular-affairs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: travel.state.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 12:37:31 2027 GMT\n  hsts: null\n- host: cadatacatalog.state.gov\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 14:02:06 2027 GMT\n  hsts: null\n- host: services6.arcgis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 22 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: state.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: arcgis.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"amazontrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bureau-of-consular-affairs/security/bureau-of-consular-affairs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Federal Government
- Passports
- Travel
- Travel Advisories
- Visa
---
