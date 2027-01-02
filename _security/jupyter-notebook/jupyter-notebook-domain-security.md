---
api_specs:
- filename: jupyter-kernel-messaging-asyncapi.yml
  format: yaml
  label: Jupyter Kernel Messaging Protocol
  slug: jupyter-kernel-messaging
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/jupyter-notebook/asyncapi/jupyter-kernel-messaging-asyncapi.yml
- filename: jupyter-notebook-authorization-api-openapi.yml
  format: yaml
  label: Jupyter Notebook Authorization API
  slug: jupyter-notebook-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyter-notebook/openapi/jupyter-notebook-authorization-api-openapi.yml
- filename: jupyter-notebook-config-api-openapi.yml
  format: yaml
  label: Jupyter Notebook Config API
  slug: jupyter-notebook-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyter-notebook/openapi/jupyter-notebook-config-api-openapi.yml
- filename: jupyter-notebook-contents-api-openapi.yml
  format: yaml
  label: Jupyter Notebook Contents API
  slug: jupyter-notebook-contents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyter-notebook/openapi/jupyter-notebook-contents-api-openapi.yml
- filename: jupyter-notebook-general-api-openapi.yml
  format: yaml
  label: Jupyter Notebook General API
  slug: jupyter-notebook-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyter-notebook/openapi/jupyter-notebook-general-api-openapi.yml
- filename: jupyter-notebook-groups-api-openapi.yml
  format: yaml
  label: Jupyter Notebook Groups API
  slug: jupyter-notebook-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyter-notebook/openapi/jupyter-notebook-groups-api-openapi.yml
- filename: jupyter-notebook-hub-api-openapi.yml
  format: yaml
  label: Jupyter Notebook Hub API
  slug: jupyter-notebook-hub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyter-notebook/openapi/jupyter-notebook-hub-api-openapi.yml
- filename: jupyter-notebook-kernels-api-openapi.yml
  format: yaml
  label: Jupyter Notebook Kernels API
  slug: jupyter-notebook-kernels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyter-notebook/openapi/jupyter-notebook-kernels-api-openapi.yml
- filename: jupyter-notebook-kernelspecs-api-openapi.yml
  format: yaml
  label: Jupyter Notebook Kernelspecs API
  slug: jupyter-notebook-kernelspecs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyter-notebook/openapi/jupyter-notebook-kernelspecs-api-openapi.yml
- filename: jupyter-notebook-proxy-api-openapi.yml
  format: yaml
  label: Jupyter Notebook Proxy API
  slug: jupyter-notebook-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyter-notebook/openapi/jupyter-notebook-proxy-api-openapi.yml
- filename: jupyter-notebook-services-api-openapi.yml
  format: yaml
  label: Jupyter Notebook Services API
  slug: jupyter-notebook-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyter-notebook/openapi/jupyter-notebook-services-api-openapi.yml
- filename: jupyter-notebook-sessions-api-openapi.yml
  format: yaml
  label: Jupyter Notebook Sessions API
  slug: jupyter-notebook-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyter-notebook/openapi/jupyter-notebook-sessions-api-openapi.yml
- filename: jupyter-notebook-terminals-api-openapi.yml
  format: yaml
  label: Jupyter Notebook Terminals API
  slug: jupyter-notebook-terminals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyter-notebook/openapi/jupyter-notebook-terminals-api-openapi.yml
- filename: jupyter-notebook-users-api-openapi.yml
  format: yaml
  label: Jupyter Notebook Users API
  slug: jupyter-notebook-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyter-notebook/openapi/jupyter-notebook-users-api-openapi.yml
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
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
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
  host: jupyter-client.readthedocs.io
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
  host: jupyter-notebook.readthedocs.io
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
name: Jupyter Notebook Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jupyter Notebook, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Jupyter Notebook
provider_slug: jupyter-notebook
slug: jupyter-notebook-domain-security
source_filename: jupyter-notebook-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jupyter.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 10:34:23 2027 GMT\n  hsts: false\n- host: jupyter-client.readthedocs.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 14:17:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: jupyter-notebook.readthedocs.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 14:17:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: jupyter.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readthedocs.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jupyter-notebook/security/jupyter-notebook-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data Science
- Interactive Computing
- Jupyter
- Machine Learning
- Notebooks
- Python
- Real-Time
---
