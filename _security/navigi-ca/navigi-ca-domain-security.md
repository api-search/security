---
api_specs:
- filename: navigi-ca-communities-api-openapi.yml
  format: yaml
  label: Navigi Communities API
  slug: navigi-ca-communities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navigi-ca/openapi/navigi-ca-communities-api-openapi.yml
- filename: navigi-ca-export-api-openapi.yml
  format: yaml
  label: Navigi Export API
  slug: navigi-ca-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navigi-ca/openapi/navigi-ca-export-api-openapi.yml
- filename: navigi-ca-navigi-ca-api-api-openapi.yml
  format: yaml
  label: Navigi Navigi.ca API
  slug: navigi-ca-navigi-ca-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navigi-ca/openapi/navigi-ca-navigi-ca-api-api-openapi.yml
- filename: navigi-ca-needs-api-openapi.yml
  format: yaml
  label: Navigi Needs API
  slug: navigi-ca-needs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navigi-ca/openapi/navigi-ca-needs-api-openapi.yml
- filename: navigi-ca-services-api-openapi.yml
  format: yaml
  label: Navigi Services API
  slug: navigi-ca-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navigi-ca/openapi/navigi-ca-services-api-openapi.yml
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
  domain: navigi.ca
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 20:10:32 2027 GMT
  host: navigi.ca
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 23 20:10:32 2027 GMT
  host: api.navigi.ca
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Navigi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Navigi, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Navigi
provider_slug: navigi-ca
slug: navigi-ca-domain-security
source_filename: navigi-ca-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: navigi.ca\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 20:10:32 2027 GMT\n  hsts: false\n- host: api.navigi.ca\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 20:10:32 2027 GMT\n  hsts: false\ndomains:\n- domain: navigi.ca\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/navigi-ca/security/navigi-ca-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Directory
- Canada
- Social Good
- Open Data
---
