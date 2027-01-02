---
api_specs:
- filename: jupyterlab-licenses-api-openapi.yml
  format: yaml
  label: JupyterLab Licenses API
  slug: jupyterlab-licenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyterlab/openapi/jupyterlab-licenses-api-openapi.yml
- filename: jupyterlab-listings-api-openapi.yml
  format: yaml
  label: JupyterLab Listings API
  slug: jupyterlab-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyterlab/openapi/jupyterlab-listings-api-openapi.yml
- filename: jupyterlab-settings-api-openapi.yml
  format: yaml
  label: JupyterLab Settings API
  slug: jupyterlab-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyterlab/openapi/jupyterlab-settings-api-openapi.yml
- filename: jupyterlab-themes-api-openapi.yml
  format: yaml
  label: JupyterLab Themes API
  slug: jupyterlab-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyterlab/openapi/jupyterlab-themes-api-openapi.yml
- filename: jupyterlab-translations-api-openapi.yml
  format: yaml
  label: JupyterLab Translations API
  slug: jupyterlab-translations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyterlab/openapi/jupyterlab-translations-api-openapi.yml
- filename: jupyterlab-workspaces-api-openapi.yml
  format: yaml
  label: JupyterLab Workspaces API
  slug: jupyterlab-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyterlab/openapi/jupyterlab-workspaces-api-openapi.yml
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
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue " amazontrust.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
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
  host: jupyterlab.readthedocs.io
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
  host: jupyterlab-server.readthedocs.io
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
name: JupyterLab Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for JupyterLab, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: JupyterLab
provider_slug: jupyterlab
slug: jupyterlab-domain-security
source_filename: jupyterlab-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jupyter.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 10:34:23 2027 GMT\n  hsts: false\n- host: jupyterlab.readthedocs.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 14:17:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: jupyterlab-server.readthedocs.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 14:17:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: jupyter.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readthedocs.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \" amazontrust.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jupyterlab/security/jupyterlab-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data Science
- Developer Tools
- Extensions
- IDE
- Interactive Computing
- Notebooks
- Python
---
