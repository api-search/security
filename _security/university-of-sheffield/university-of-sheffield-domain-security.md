---
api_specs:
- filename: university-of-sheffield-admin-api-openapi.yml
  format: yaml
  label: University of Sheffield Admin API
  slug: university-of-sheffield-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-sheffield/openapi/university-of-sheffield-admin-api-openapi.yml
- filename: university-of-sheffield-api-auth-api-openapi.yml
  format: yaml
  label: University of Sheffield API Auth API
  slug: university-of-sheffield-api-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-sheffield/openapi/university-of-sheffield-api-auth-api-openapi.yml
- filename: university-of-sheffield-auth-api-openapi.yml
  format: yaml
  label: University of Sheffield Auth API
  slug: university-of-sheffield-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-sheffield/openapi/university-of-sheffield-auth-api-openapi.yml
- filename: university-of-sheffield-health-api-openapi.yml
  format: yaml
  label: University of Sheffield Health API
  slug: university-of-sheffield-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-sheffield/openapi/university-of-sheffield-health-api-openapi.yml
- filename: university-of-sheffield-metrics-api-openapi.yml
  format: yaml
  label: University of Sheffield Metrics API
  slug: university-of-sheffield-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-sheffield/openapi/university-of-sheffield-metrics-api-openapi.yml
- filename: university-of-sheffield-pvforecast-api-openapi.yml
  format: yaml
  label: University of Sheffield Pvforecast API
  slug: university-of-sheffield-pvforecast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-sheffield/openapi/university-of-sheffield-pvforecast-api-openapi.yml
- filename: university-of-sheffield-pvlive-api-openapi.yml
  format: yaml
  label: University of Sheffield Pvlive API
  slug: university-of-sheffield-pvlive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-sheffield/openapi/university-of-sheffield-pvlive-api-openapi.yml
- filename: university-of-sheffield-pvlive-eu-api-openapi.yml
  format: yaml
  label: University of Sheffield Pvlive Eu API
  slug: university-of-sheffield-pvlive-eu-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-sheffield/openapi/university-of-sheffield-pvlive-eu-api-openapi.yml
- filename: university-of-sheffield-user-api-openapi.yml
  format: yaml
  label: University of Sheffield User API
  slug: university-of-sheffield-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-sheffield/openapi/university-of-sheffield-user-api-openapi.yml
- filename: university-of-sheffield-users-api-openapi.yml
  format: yaml
  label: University of Sheffield Users API
  slug: university-of-sheffield-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-sheffield/openapi/university-of-sheffield-users-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issuewild "sectigo.com"
  - 0 issue "godaddy.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 iodef "mailto:soc@sheffield.ac.uk"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: sheffield.ac.uk
  spf: true
- caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "godaddy.com"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "letsencrypt.org"
  - 0 iodef "mailto:soc@sheffield.ac.uk"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: shef.ac.uk
  spf: true
hosts:
- cert_expires: Jun  3 23:59:59 2027 GMT
  host: www.sheffield.ac.uk
  hsts: true
  hsts_max_age: 31557600
  https: true
  tls_version: TLSv1.3
- cert_expires: Jun  3 23:59:59 2027 GMT
  host: idp.shef.ac.uk
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jun  8 00:13:56 2027 GMT
  host: orda.shef.ac.uk
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of Sheffield Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Sheffield, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: University of Sheffield
provider_slug: university-of-sheffield
slug: university-of-sheffield-domain-security
source_filename: university-of-sheffield-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sheffield.ac.uk\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: idp.shef.ac.uk\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: orda.shef.ac.uk\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  8 00:13:56 2027 GMT\n  hsts: false\ndomains:\n- domain: sheffield.ac.uk\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 iodef \"mailto:soc@sheffield.ac.uk\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n- domain: shef.ac.uk\n  dnssec: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue\
  \ \"letsencrypt.org\"\n  - 0 issue \"godaddy.com\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 iodef \"mailto:soc@sheffield.ac.uk\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-sheffield/security/university-of-sheffield-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- United Kingdom
- Russell Group
- Research Data
- Open Access
- OAI-PMH
- Identity Federation
- Solar Energy
- Energy Data
- Research Computing
---
