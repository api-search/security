---
api_specs:
- filename: jupyterhub-activity-api-openapi.yml
  format: yaml
  label: JupyterHub Activity API
  slug: jupyterhub-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyterhub/openapi/jupyterhub-activity-api-openapi.yml
- filename: jupyterhub-admin-api-openapi.yml
  format: yaml
  label: JupyterHub Admin API
  slug: jupyterhub-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyterhub/openapi/jupyterhub-admin-api-openapi.yml
- filename: jupyterhub-authorizations-api-openapi.yml
  format: yaml
  label: JupyterHub Authorizations API
  slug: jupyterhub-authorizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyterhub/openapi/jupyterhub-authorizations-api-openapi.yml
- filename: jupyterhub-general-api-openapi.yml
  format: yaml
  label: JupyterHub General API
  slug: jupyterhub-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyterhub/openapi/jupyterhub-general-api-openapi.yml
- filename: jupyterhub-groups-api-openapi.yml
  format: yaml
  label: JupyterHub Groups API
  slug: jupyterhub-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyterhub/openapi/jupyterhub-groups-api-openapi.yml
- filename: jupyterhub-proxy-api-openapi.yml
  format: yaml
  label: JupyterHub Proxy API
  slug: jupyterhub-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyterhub/openapi/jupyterhub-proxy-api-openapi.yml
- filename: jupyterhub-servers-api-openapi.yml
  format: yaml
  label: JupyterHub Servers API
  slug: jupyterhub-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyterhub/openapi/jupyterhub-servers-api-openapi.yml
- filename: jupyterhub-services-api-openapi.yml
  format: yaml
  label: JupyterHub Services API
  slug: jupyterhub-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyterhub/openapi/jupyterhub-services-api-openapi.yml
- filename: jupyterhub-tokens-api-openapi.yml
  format: yaml
  label: JupyterHub Tokens API
  slug: jupyterhub-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyterhub/openapi/jupyterhub-tokens-api-openapi.yml
- filename: jupyterhub-users-api-openapi.yml
  format: yaml
  label: JupyterHub Users API
  slug: jupyterhub-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyterhub/openapi/jupyterhub-users-api-openapi.yml
- filename: jupyterhub-oauth2-api-openapi.yml
  format: yaml
  label: JupyterHub O Auth2 API
  slug: jupyterhub-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jupyterhub/openapi/jupyterhub-oauth2-api-openapi.yml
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: JupyterHub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for JupyterHub, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: JupyterHub
provider_slug: jupyterhub
slug: jupyterhub-domain-security
source_filename: jupyterhub-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jupyter.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 10:34:23 2027 GMT\n  hsts: false\n- host: jupyterhub.readthedocs.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 14:17:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: jupyter.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readthedocs.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\
  \n  - 0 issuewild \"ssl.com\"\n  - 0 issue \" amazontrust.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jupyterhub/security/jupyterhub-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Authentication
- Data Science
- Education
- Hub
- Multi-User
- Notebooks
- OAuth
- Python
---
