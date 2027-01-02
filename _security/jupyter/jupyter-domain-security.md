---
api_specs:
- filename: jupyter-config-api-openapi.yml
  format: yaml
  label: Jupyter Config API
  slug: jupyter-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyter/openapi/jupyter-config-api-openapi.yml
- filename: jupyter-contents-api-openapi.yml
  format: yaml
  label: Jupyter Contents API
  slug: jupyter-contents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyter/openapi/jupyter-contents-api-openapi.yml
- filename: jupyter-jupyter-server-rest-api-api-openapi.yml
  format: yaml
  label: Jupyter Server REST API
  slug: jupyter-jupyter-server-rest-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyter/openapi/jupyter-jupyter-server-rest-api-api-openapi.yml
- filename: jupyter-kernels-api-openapi.yml
  format: yaml
  label: Jupyter Kernels API
  slug: jupyter-kernels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyter/openapi/jupyter-kernels-api-openapi.yml
- filename: jupyter-kernelspecs-api-openapi.yml
  format: yaml
  label: Jupyter Kernelspecs API
  slug: jupyter-kernelspecs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyter/openapi/jupyter-kernelspecs-api-openapi.yml
- filename: jupyter-me-api-openapi.yml
  format: yaml
  label: Jupyter Me API
  slug: jupyter-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyter/openapi/jupyter-me-api-openapi.yml
- filename: jupyter-sessions-api-openapi.yml
  format: yaml
  label: Jupyter Sessions API
  slug: jupyter-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyter/openapi/jupyter-sessions-api-openapi.yml
- filename: jupyter-status-api-openapi.yml
  format: yaml
  label: Jupyter Status API
  slug: jupyter-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyter/openapi/jupyter-status-api-openapi.yml
- filename: jupyter-terminals-api-openapi.yml
  format: yaml
  label: Jupyter Terminals API
  slug: jupyter-terminals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyter/openapi/jupyter-terminals-api-openapi.yml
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
  domain: jupyter.org
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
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
- cert_expires: Jan 17 10:34:23 2027 GMT
  host: jupyter.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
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
- cert_expires: Feb 20 14:17:17 2027 GMT
  host: jupyterhub.readthedocs.io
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Jupyter Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jupyter, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Jupyter
provider_slug: jupyter
slug: jupyter-domain-security
source_filename: jupyter-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jupyter.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 10:34:23 2027 GMT\n  hsts: false\n- host: jupyter-server.readthedocs.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 14:17:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: jupyterhub.readthedocs.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 14:17:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: jupyter.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readthedocs.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jupyter/security/jupyter-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data Science
- Education
- Interactive Computing
- Notebooks
- Python
- Scientific Computing
- Jupyter
---
