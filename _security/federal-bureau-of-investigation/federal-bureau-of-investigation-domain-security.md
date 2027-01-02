---
api_specs:
- filename: federal-bureau-of-investigation-artcrimes-api-openapi.yml
  format: yaml
  label: Federal Bureau of Investigation Artcrimes API
  slug: federal-bureau-of-investigation-artcrimes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/federal-bureau-of-investigation/openapi/federal-bureau-of-investigation-artcrimes-api-openapi.yml
- filename: federal-bureau-of-investigation-wanted-api-openapi.yml
  format: yaml
  label: Federal Bureau of Investigation Wanted API
  slug: federal-bureau-of-investigation-wanted-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/federal-bureau-of-investigation/openapi/federal-bureau-of-investigation-wanted-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  - 0 issue "entrust.net"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: fbi.gov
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
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: usa.gov
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - microsoft
hosts:
- cert_expires: Feb  3 04:53:00 2027 GMT
  host: www.fbi.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: crime-data-explorer.fbi.gov
  https: false
  https_record:
    present: false
- cert_expires: Mar  8 20:21:01 2027 GMT
  host: api.usa.gov
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Federal Bureau of Investigation Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Federal Bureau of Investigation, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Federal Bureau of Investigation
provider_slug: federal-bureau-of-investigation
slug: federal-bureau-of-investigation-domain-security
source_filename: federal-bureau-of-investigation-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fbi.gov\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 04:53:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: crime-data-explorer.fbi.gov\n  https_record:\n    present: false\n  https: false\n- host: api.usa.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 20:21:01 2027 GMT\n  hsts: null\ndomains:\n- domain: fbi.gov\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"entrust.net\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - apple\n  - google\n  - microsoft\n  mx:\
  \ 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: usa.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - microsoft\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/federal-bureau-of-investigation/security/federal-bureau-of-investigation-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- FBI
- Federal Government
- Government
- Law Enforcement
- Crime
- Public APIs
---
