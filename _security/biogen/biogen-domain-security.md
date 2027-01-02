---
api_specs:
- filename: biogen-keys-api-openapi.yml
  format: yaml
  label: Biogen Keys API
  slug: biogen-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/biogen/openapi/biogen-keys-api-openapi.yml
- filename: biogen-services-api-openapi.yml
  format: yaml
  label: Biogen Services API
  slug: biogen-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/biogen/openapi/biogen-services-api-openapi.yml
- filename: biogen-export-api-openapi.yml
  format: yaml
  label: Biogen Export API
  slug: biogen-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/biogen/openapi/biogen-export-api-openapi.yml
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
  domain: biogen.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - apple
  - atlassian
  - docusign
  - facebook
  - globalsign
  - google
  - microsoft
hosts:
- cert_expires: Apr 22 23:59:59 2027 GMT
  host: developer.biogen.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 21 14:38:53 2027 GMT
  host: www.biogen.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 10 23:59:59 2027 GMT
  host: dev1.api.biogen.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Biogen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Biogen, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Biogen
provider_slug: biogen
slug: biogen-domain-security
source_filename: biogen-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.biogen.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 22 23:59:59 2027 GMT\n  hsts: null\n- host: www.biogen.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 21 14:38:53 2027 GMT\n  hsts: null\n- host: dev1.api.biogen.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: biogen.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - globalsign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/biogen/security/biogen-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Biotechnology
- Healthcare
- Life Sciences
- Pharmaceuticals
- Neurology
- Fortune 500
---
