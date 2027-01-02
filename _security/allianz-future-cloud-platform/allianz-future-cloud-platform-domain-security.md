---
api_specs:
- filename: allianz-future-cloud-platform-deployments-api-openapi.yml
  format: yaml
  label: Allianz Future Cloud Platform Deployments API
  slug: allianz-future-cloud-platform-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allianz-future-cloud-platform/openapi/allianz-future-cloud-platform-deployments-api-openapi.yml
- filename: allianz-future-cloud-platform-infrastructure-api-openapi.yml
  format: yaml
  label: Allianz Future Cloud Platform Infrastructure API
  slug: allianz-future-cloud-platform-infrastructure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allianz-future-cloud-platform/openapi/allianz-future-cloud-platform-infrastructure-api-openapi.yml
- filename: allianz-future-cloud-platform-namespaces-api-openapi.yml
  format: yaml
  label: Allianz Future Cloud Platform Namespaces API
  slug: allianz-future-cloud-platform-namespaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allianz-future-cloud-platform/openapi/allianz-future-cloud-platform-namespaces-api-openapi.yml
- filename: allianz-future-cloud-platform-observability-api-openapi.yml
  format: yaml
  label: Allianz Future Cloud Platform Observability API
  slug: allianz-future-cloud-platform-observability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allianz-future-cloud-platform/openapi/allianz-future-cloud-platform-observability-api-openapi.yml
- filename: allianz-future-cloud-platform-services-api-openapi.yml
  format: yaml
  label: Allianz Future Cloud Platform Services API
  slug: allianz-future-cloud-platform-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allianz-future-cloud-platform/openapi/allianz-future-cloud-platform-services-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: allianz.com
  mta_sts: true
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - atlassian
  - cisco
  - google
  - webex
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cncf.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Feb  6 09:37:49 2027 GMT
  host: www.allianz.com
  hsts: null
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
- cert_expires: Jan 31 14:51:11 2027 GMT
  host: architecture.cncf.io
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
- host: platform.allianz.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Allianz Future Cloud Platform Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Allianz Future Cloud Platform, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Allianz Future Cloud Platform
provider_slug: allianz-future-cloud-platform
slug: allianz-future-cloud-platform-domain-security
source_filename: allianz-future-cloud-platform-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.allianz.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 09:37:49 2027 GMT\n  hsts: null\n- host: architecture.cncf.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 14:51:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: platform.allianz.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: allianz.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - cisco\n  - google\n  - webex\n  mx: 2\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: cncf.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/allianz-future-cloud-platform/security/allianz-future-cloud-platform-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cloud Platform
- Enterprise
- Financial Services
- Insurance
- Platform Engineering
- Kubernetes
---
