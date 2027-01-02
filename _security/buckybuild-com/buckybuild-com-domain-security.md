---
api_specs:
- filename: buckybuild-com-addresses-api-openapi.yml
  format: yaml
  label: Bucky Addresses API
  slug: buckybuild-com-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buckybuild-com/openapi/buckybuild-com-addresses-api-openapi.yml
- filename: buckybuild-com-citations-api-openapi.yml
  format: yaml
  label: Bucky Citations API
  slug: buckybuild-com-citations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buckybuild-com/openapi/buckybuild-com-citations-api-openapi.yml
- filename: buckybuild-com-coverage-api-openapi.yml
  format: yaml
  label: Bucky Coverage API
  slug: buckybuild-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buckybuild-com/openapi/buckybuild-com-coverage-api-openapi.yml
- filename: buckybuild-com-credentials-api-openapi.yml
  format: yaml
  label: Bucky Credentials API
  slug: buckybuild-com-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buckybuild-com/openapi/buckybuild-com-credentials-api-openapi.yml
- filename: buckybuild-com-feasibility-api-openapi.yml
  format: yaml
  label: Bucky Feasibility API
  slug: buckybuild-com-feasibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buckybuild-com/openapi/buckybuild-com-feasibility-api-openapi.yml
- filename: buckybuild-com-marketplace-api-openapi.yml
  format: yaml
  label: Bucky Marketplace API
  slug: buckybuild-com-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buckybuild-com/openapi/buckybuild-com-marketplace-api-openapi.yml
- filename: buckybuild-com-sites-api-openapi.yml
  format: yaml
  label: Bucky Sites API
  slug: buckybuild-com-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buckybuild-com/openapi/buckybuild-com-sites-api-openapi.yml
- filename: buckybuild-com-usage-api-openapi.yml
  format: yaml
  label: Bucky Usage API
  slug: buckybuild-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buckybuild-com/openapi/buckybuild-com-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: buckybuild.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 05:42:25 2027 GMT
  host: buckybuild.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Bucky Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bucky, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Bucky
provider_slug: buckybuild-com
slug: buckybuild-com-domain-security
source_filename: buckybuild-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: buckybuild.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 05:42:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: buckybuild.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/buckybuild-com/security/buckybuild-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Real Estate
- Zoning
- Mapping
- Data API
- Visualization
- Company
---
