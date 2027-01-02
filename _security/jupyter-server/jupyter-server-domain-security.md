---
api_specs:
- filename: jupyter-server-checkpoints-api-openapi.yml
  format: yaml
  label: Jupyter Server Checkpoints API
  slug: jupyter-server-checkpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyter-server/openapi/jupyter-server-checkpoints-api-openapi.yml
- filename: jupyter-server-config-api-openapi.yml
  format: yaml
  label: Jupyter Server Config API
  slug: jupyter-server-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyter-server/openapi/jupyter-server-config-api-openapi.yml
- filename: jupyter-server-contents-api-openapi.yml
  format: yaml
  label: Jupyter Server Contents API
  slug: jupyter-server-contents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyter-server/openapi/jupyter-server-contents-api-openapi.yml
- filename: jupyter-server-general-api-openapi.yml
  format: yaml
  label: Jupyter Server General API
  slug: jupyter-server-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyter-server/openapi/jupyter-server-general-api-openapi.yml
- filename: jupyter-server-kernels-api-openapi.yml
  format: yaml
  label: Jupyter Server Kernels API
  slug: jupyter-server-kernels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyter-server/openapi/jupyter-server-kernels-api-openapi.yml
- filename: jupyter-server-kernelspecs-api-openapi.yml
  format: yaml
  label: Jupyter Server Kernelspecs API
  slug: jupyter-server-kernelspecs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyter-server/openapi/jupyter-server-kernelspecs-api-openapi.yml
- filename: jupyter-server-sessions-api-openapi.yml
  format: yaml
  label: Jupyter Server Sessions API
  slug: jupyter-server-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyter-server/openapi/jupyter-server-sessions-api-openapi.yml
- filename: jupyter-server-terminals-api-openapi.yml
  format: yaml
  label: Jupyter Server Terminals API
  slug: jupyter-server-terminals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyter-server/openapi/jupyter-server-terminals-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readthedocs.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 20 14:17:17 2027 GMT
  host: jupyter-server.readthedocs.io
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Jupyter Server Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jupyter Server, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Jupyter Server
provider_slug: jupyter-server
slug: jupyter-server-domain-security
source_filename: jupyter-server-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jupyter-server.readthedocs.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 14:17:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: readthedocs.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jupyter-server/security/jupyter-server-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Compute
- Interactive Computing
- Kernel
- Notebooks
- Portable
- Workbooks
---
