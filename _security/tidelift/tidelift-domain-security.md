---
api_specs:
- filename: tidelift-alignments-api-openapi.yml
  format: yaml
  label: Tidelift Alignments API
  slug: tidelift-alignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tidelift/openapi/tidelift-alignments-api-openapi.yml
- filename: tidelift-attestations-api-openapi.yml
  format: yaml
  label: Tidelift Attestations API
  slug: tidelift-attestations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tidelift/openapi/tidelift-attestations-api-openapi.yml
- filename: tidelift-authentication-api-openapi.yml
  format: yaml
  label: Tidelift Authentication API
  slug: tidelift-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tidelift/openapi/tidelift-authentication-api-openapi.yml
- filename: tidelift-basic-examples-api-openapi.yml
  format: yaml
  label: Tidelift Basic Examples API
  slug: tidelift-basic-examples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tidelift/openapi/tidelift-basic-examples-api-openapi.yml
- filename: tidelift-catalog-releases-api-openapi.yml
  format: yaml
  label: Tidelift Catalog Releases API
  slug: tidelift-catalog-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tidelift/openapi/tidelift-catalog-releases-api-openapi.yml
- filename: tidelift-catalogs-api-openapi.yml
  format: yaml
  label: Tidelift Catalogs API
  slug: tidelift-catalogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tidelift/openapi/tidelift-catalogs-api-openapi.yml
- filename: tidelift-catalogstandards-api-openapi.yml
  format: yaml
  label: Tidelift CatalogStandards API
  slug: tidelift-catalogstandards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tidelift/openapi/tidelift-catalogstandards-api-openapi.yml
- filename: tidelift-groups-api-openapi.yml
  format: yaml
  label: Tidelift Groups API
  slug: tidelift-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tidelift/openapi/tidelift-groups-api-openapi.yml
- filename: tidelift-licenses-api-openapi.yml
  format: yaml
  label: Tidelift Licenses API
  slug: tidelift-licenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tidelift/openapi/tidelift-licenses-api-openapi.yml
- filename: tidelift-packages-api-openapi.yml
  format: yaml
  label: Tidelift Packages API
  slug: tidelift-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tidelift/openapi/tidelift-packages-api-openapi.yml
- filename: tidelift-projects-api-openapi.yml
  format: yaml
  label: Tidelift Projects API
  slug: tidelift-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tidelift/openapi/tidelift-projects-api-openapi.yml
- filename: tidelift-releases-api-openapi.yml
  format: yaml
  label: Tidelift Releases API
  slug: tidelift-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tidelift/openapi/tidelift-releases-api-openapi.yml
- filename: tidelift-reports-api-openapi.yml
  format: yaml
  label: Tidelift Reports API
  slug: tidelift-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tidelift/openapi/tidelift-reports-api-openapi.yml
- filename: tidelift-users-api-openapi.yml
  format: yaml
  label: Tidelift Users API
  slug: tidelift-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tidelift/openapi/tidelift-users-api-openapi.yml
- filename: tidelift-vulnerabilities-api-openapi.yml
  format: yaml
  label: Tidelift Vulnerabilities API
  slug: tidelift-vulnerabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tidelift/openapi/tidelift-vulnerabilities-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issuewild "sectigo.com"
  - 0 iodef "mailto:security@tidelift.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tidelift.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - slack
hosts:
- cert_expires: May 29 00:30:30 2027 GMT
  host: tidelift.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 29 00:30:30 2027 GMT
  host: api.tidelift.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Tidelift Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tidelift, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Tidelift
provider_slug: tidelift
slug: tidelift-domain-security
source_filename: tidelift-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tidelift.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 00:30:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.tidelift.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 00:30:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tidelift.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 iodef \"mailto:security@tidelift.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  - microsoft\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/tidelift/security/tidelift-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Open Source
- Software Supply Chain
- Dependency Management
- Application Security
- SBOM
- License Compliance
- Vulnerability Management
- Developer Tools
---
