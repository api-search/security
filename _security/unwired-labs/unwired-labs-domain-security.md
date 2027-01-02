---
api_specs:
- filename: unwired-labs-balance-api-openapi.yml
  format: yaml
  label: Unwired Labs (incl. OpenCelliD) BALANCE API
  slug: unwired-labs-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unwired-labs/openapi/unwired-labs-balance-api-openapi.yml
- filename: unwired-labs-geolocation-api-openapi.yml
  format: yaml
  label: Unwired Labs (incl. OpenCelliD) GEOLOCATION API
  slug: unwired-labs-geolocation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unwired-labs/openapi/unwired-labs-geolocation-api-openapi.yml
- filename: unwired-labs-reverse-api-openapi.yml
  format: yaml
  label: Unwired Labs (incl. OpenCelliD) REVERSE API
  slug: unwired-labs-reverse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unwired-labs/openapi/unwired-labs-reverse-api-openapi.yml
- filename: unwired-labs-search-api-openapi.yml
  format: yaml
  label: Unwired Labs (incl. OpenCelliD) SEARCH API
  slug: unwired-labs-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unwired-labs/openapi/unwired-labs-search-api-openapi.yml
- filename: unwired-labs-timezone-api-openapi.yml
  format: yaml
  label: Unwired Labs (incl. OpenCelliD) Timezone API
  slug: unwired-labs-timezone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unwired-labs/openapi/unwired-labs-timezone-api-openapi.yml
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
  domain: unwiredlabs.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - apple
  - google
hosts:
- cert_expires: Mar  3 22:26:16 2027 GMT
  host: unwiredlabs.com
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
- cert_expires: Mar  3 22:26:16 2027 GMT
  host: us1.unwiredlabs.com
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
name: Unwired Labs (incl. OpenCelliD) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Unwired Labs (incl. OpenCelliD), probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Unwired Labs (incl. OpenCelliD)
provider_slug: unwired-labs
slug: unwired-labs-domain-security
source_filename: unwired-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: unwiredlabs.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 22:26:16 2027 GMT\n  hsts: false\n- host: us1.unwiredlabs.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 22:26:16 2027 GMT\n  hsts: false\ndomains:\n- domain: unwiredlabs.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unwired-labs/security/unwired-labs-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Location API
- Geolocation
- Mapping
- OpenCelliD
---
