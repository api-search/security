---
api_specs:
- filename: copyleaksplagiarismchecker-ai-image-detector-async-api-openapi.yml
  format: yaml
  label: Copyleaksplagiarismchecker Ai Image Detector Async API
  slug: copyleaksplagiarismchecker-ai-image-detector-async-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copyleaksplagiarismchecker/openapi/copyleaksplagiarismchecker-ai-image-detector-async-api-openapi.yml
- filename: copyleaksplagiarismchecker-ai-video-detector-api-openapi.yml
  format: yaml
  label: Copyleaksplagiarismchecker Ai Video Detector API
  slug: copyleaksplagiarismchecker-ai-video-detector-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copyleaksplagiarismchecker/openapi/copyleaksplagiarismchecker-ai-video-detector-api-openapi.yml
- filename: copyleaksplagiarismchecker-downloads-api-openapi.yml
  format: yaml
  label: Copyleaksplagiarismchecker Downloads API
  slug: copyleaksplagiarismchecker-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copyleaksplagiarismchecker/openapi/copyleaksplagiarismchecker-downloads-api-openapi.yml
- filename: copyleaksplagiarismchecker-my-scan-123-api-openapi.yml
  format: yaml
  label: Copyleaksplagiarismchecker My Scan 123 API
  slug: copyleaksplagiarismchecker-my-scan-123-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copyleaksplagiarismchecker/openapi/copyleaksplagiarismchecker-my-scan-123-api-openapi.yml
- filename: copyleaksplagiarismchecker-repositories-api-openapi.yml
  format: yaml
  label: Copyleaksplagiarismchecker Repositories API
  slug: copyleaksplagiarismchecker-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copyleaksplagiarismchecker/openapi/copyleaksplagiarismchecker-repositories-api-openapi.yml
- filename: copyleaksplagiarismchecker-scans-api-openapi.yml
  format: yaml
  label: Copyleaksplagiarismchecker Scans API
  slug: copyleaksplagiarismchecker-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copyleaksplagiarismchecker/openapi/copyleaksplagiarismchecker-scans-api-openapi.yml
- filename: copyleaksplagiarismchecker-writer-detector-api-openapi.yml
  format: yaml
  label: Copyleaksplagiarismchecker Writer Detector API
  slug: copyleaksplagiarismchecker-writer-detector-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copyleaksplagiarismchecker/openapi/copyleaksplagiarismchecker-writer-detector-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "cloudflare.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: copyleaks.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - postman
  - stripe
hosts:
- cert_expires: Feb 15 20:38:58 2027 GMT
  host: copyleaks.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb 15 20:38:58 2027 GMT
  host: docs.copyleaks.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb 15 20:38:58 2027 GMT
  host: api.copyleaks.com
  hsts: true
  hsts_max_age: 15552000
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
name: Copyleaksplagiarismchecker Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Copyleaksplagiarismchecker, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Copyleaksplagiarismchecker
provider_slug: copyleaksplagiarismchecker
slug: copyleaksplagiarismchecker-domain-security
source_filename: copyleaksplagiarismchecker-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: copyleaks.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 20:38:58 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.copyleaks.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 20:38:58 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.copyleaks.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 20:38:58 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: copyleaks.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0\
  \ issue \"cloudflare.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - postman\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/copyleaksplagiarismchecker/security/copyleaksplagiarismchecker-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- AI Detection
- Plagiarism Checker
- Content Integrity
- Education
- Enterprise
- Media Publishing
- API Integration
---
