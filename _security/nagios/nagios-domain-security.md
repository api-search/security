---
api_specs:
- filename: nagios-config-api-openapi.yml
  format: yaml
  label: Nagios Config API
  slug: nagios-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagios/openapi/nagios-config-api-openapi.yml
- filename: nagios-cpu-api-openapi.yml
  format: yaml
  label: Nagios CPU API
  slug: nagios-cpu-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagios/openapi/nagios-cpu-api-openapi.yml
- filename: nagios-disk-api-openapi.yml
  format: yaml
  label: Nagios Disk API
  slug: nagios-disk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagios/openapi/nagios-disk-api-openapi.yml
- filename: nagios-interface-api-openapi.yml
  format: yaml
  label: Nagios Interface API
  slug: nagios-interface-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagios/openapi/nagios-interface-api-openapi.yml
- filename: nagios-memory-api-openapi.yml
  format: yaml
  label: Nagios Memory API
  slug: nagios-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagios/openapi/nagios-memory-api-openapi.yml
- filename: nagios-objects-api-openapi.yml
  format: yaml
  label: Nagios Objects API
  slug: nagios-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagios/openapi/nagios-objects-api-openapi.yml
- filename: nagios-plugins-api-openapi.yml
  format: yaml
  label: Nagios Plugins API
  slug: nagios-plugins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagios/openapi/nagios-plugins-api-openapi.yml
- filename: nagios-processes-api-openapi.yml
  format: yaml
  label: Nagios Processes API
  slug: nagios-processes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagios/openapi/nagios-processes-api-openapi.yml
- filename: nagios-services-api-openapi.yml
  format: yaml
  label: Nagios Services API
  slug: nagios-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagios/openapi/nagios-services-api-openapi.yml
- filename: nagios-submission-api-openapi.yml
  format: yaml
  label: Nagios Submission API
  slug: nagios-submission-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagios/openapi/nagios-submission-api-openapi.yml
- filename: nagios-system-api-openapi.yml
  format: yaml
  label: Nagios System API
  slug: nagios-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagios/openapi/nagios-system-api-openapi.yml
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
  domain: nagios.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nagios.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Mar  4 02:44:46 2027 GMT
  host: www.nagios.org
  hsts: false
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
- cert_expires: Feb  3 07:33:02 2027 GMT
  host: support.nagios.com
  hsts: true
  hsts_max_age: 15768000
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
name: Nagios Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nagios, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Nagios
provider_slug: nagios
slug: nagios-domain-security
source_filename: nagios-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nagios.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 02:44:46 2027 GMT\n  hsts: false\n- host: support.nagios.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 07:33:02 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\ndomains:\n- domain: nagios.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: nagios.com\n  dnssec: false\n\
  \  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nagios/security/nagios-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Monitoring
- Infrastructure Monitoring
- Network Monitoring
- Open Source
- IT Operations
- Alerting
- Observability
- Nagios XI
- Nagios Core
- NCPA
- NRPE
- NSCA
- NRDP
---
