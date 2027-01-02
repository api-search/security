---
api_specs:
- filename: http-toolkit-client-api-openapi.yml
  format: yaml
  label: HTTP Toolkit Client API
  slug: http-toolkit-client-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/http-toolkit/openapi/http-toolkit-client-api-openapi.yml
- filename: http-toolkit-config-api-openapi.yml
  format: yaml
  label: HTTP Toolkit Config API
  slug: http-toolkit-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/http-toolkit/openapi/http-toolkit-config-api-openapi.yml
- filename: http-toolkit-interceptors-api-openapi.yml
  format: yaml
  label: HTTP Toolkit Interceptors API
  slug: http-toolkit-interceptors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/http-toolkit/openapi/http-toolkit-interceptors-api-openapi.yml
- filename: http-toolkit-server-api-openapi.yml
  format: yaml
  label: HTTP Toolkit Server API
  slug: http-toolkit-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/http-toolkit/openapi/http-toolkit-server-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: httptoolkit.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 16 13:24:24 2027 GMT
  host: httptoolkit.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - http/1.1
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: HTTP Toolkit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HTTP Toolkit, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: HTTP Toolkit
provider_slug: http-toolkit
slug: http-toolkit-domain-security
source_filename: http-toolkit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: httptoolkit.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - http/1.1\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 13:24:24 2027 GMT\n  hsts: false\ndomains:\n- domain: httptoolkit.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/http-toolkit/security/http-toolkit-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- HTTP
- Debugging
- Proxy
- Interception
- Mocking
- Testing
- Developer Tools
- Open Source
---
