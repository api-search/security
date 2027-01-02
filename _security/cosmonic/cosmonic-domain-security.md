---
api_specs:
- filename: cosmonic-cosmonic-api-api-openapi.yml
  format: yaml
  label: Cosmonic Cosmonic API
  slug: cosmonic-cosmonic-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmonic/openapi/cosmonic-cosmonic-api-api-openapi.yml
- filename: cosmonic-cosmonic-labs-api-openapi.yml
  format: yaml
  label: Cosmonic Cosmonic Labs API
  slug: cosmonic-cosmonic-labs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmonic/openapi/cosmonic-cosmonic-labs-api-openapi.yml
- filename: cosmonic-detect-api-openapi.yml
  format: yaml
  label: Cosmonic Detect API
  slug: cosmonic-detect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmonic/openapi/cosmonic-detect-api-openapi.yml
- filename: cosmonic-error-api-openapi.yml
  format: yaml
  label: Cosmonic Error API
  slug: cosmonic-error-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmonic/openapi/cosmonic-error-api-openapi.yml
- filename: cosmonic-form-api-openapi.yml
  format: yaml
  label: Cosmonic Form API
  slug: cosmonic-form-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmonic/openapi/cosmonic-form-api-openapi.yml
- filename: cosmonic-headers-api-openapi.yml
  format: yaml
  label: Cosmonic Headers API
  slug: cosmonic-headers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmonic/openapi/cosmonic-headers-api-openapi.yml
- filename: cosmonic-myfile-api-openapi.yml
  format: yaml
  label: Cosmonic Myfile API
  slug: cosmonic-myfile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmonic/openapi/cosmonic-myfile-api-openapi.yml
- filename: cosmonic-pkiops-api-openapi.yml
  format: yaml
  label: Cosmonic Pkiops API
  slug: cosmonic-pkiops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmonic/openapi/cosmonic-pkiops-api-openapi.yml
- filename: cosmonic-post-api-openapi.yml
  format: yaml
  label: Cosmonic Post API
  slug: cosmonic-post-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmonic/openapi/cosmonic-post-api-openapi.yml
- filename: cosmonic-workloads-api-openapi.yml
  format: yaml
  label: Cosmonic Workloads API
  slug: cosmonic-workloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmonic/openapi/cosmonic-workloads-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cosmonic.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Feb 24 21:20:14 2027 GMT
  host: cosmonic.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Cosmonic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cosmonic, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Cosmonic
provider_slug: cosmonic
slug: cosmonic-domain-security
source_filename: cosmonic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cosmonic.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 21:20:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: cosmonic.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cosmonic/security/cosmonic-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Sandbox
- Cloud
- Platform
- Wasm
---
