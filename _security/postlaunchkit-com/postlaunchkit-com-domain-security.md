---
api_specs:
- filename: postlaunchkit-com-audit-api-openapi.yml
  format: yaml
  label: PostLaunchKit Audit API
  slug: postlaunchkit-com-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlaunchkit-com/openapi/postlaunchkit-com-audit-api-openapi.yml
- filename: postlaunchkit-com-categories-api-openapi.yml
  format: yaml
  label: PostLaunchKit Categories API
  slug: postlaunchkit-com-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlaunchkit-com/openapi/postlaunchkit-com-categories-api-openapi.yml
- filename: postlaunchkit-com-launch-directories-api-openapi.yml
  format: yaml
  label: PostLaunchKit Launch Directories API
  slug: postlaunchkit-com-launch-directories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlaunchkit-com/openapi/postlaunchkit-com-launch-directories-api-openapi.yml
- filename: postlaunchkit-com-projects-api-openapi.yml
  format: yaml
  label: PostLaunchKit Projects API
  slug: postlaunchkit-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlaunchkit-com/openapi/postlaunchkit-com-projects-api-openapi.yml
- filename: postlaunchkit-com-submissions-api-openapi.yml
  format: yaml
  label: PostLaunchKit Submissions API
  slug: postlaunchkit-com-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlaunchkit-com/openapi/postlaunchkit-com-submissions-api-openapi.yml
- filename: postlaunchkit-com-submit-api-openapi.yml
  format: yaml
  label: PostLaunchKit Submit API
  slug: postlaunchkit-com-submit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlaunchkit-com/openapi/postlaunchkit-com-submit-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: postlaunchkit.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 03:13:55 2027 GMT
  host: postlaunchkit.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PostLaunchKit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PostLaunchKit, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: PostLaunchKit
provider_slug: postlaunchkit-com
slug: postlaunchkit-com-domain-security
source_filename: postlaunchkit-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: postlaunchkit.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 03:13:55 2027 GMT\n  hsts: null\ndomains:\n- domain: postlaunchkit.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/postlaunchkit-com/security/postlaunchkit-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Directory
- Tools
- Artificial Intelligence
- Launches
- Free
---
