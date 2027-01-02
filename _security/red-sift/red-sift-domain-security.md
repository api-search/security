---
api_specs:
- filename: red-sift-audit-logs-api-openapi.yml
  format: yaml
  label: Red Sift Audit Logs API
  slug: red-sift-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-audit-logs-api-openapi.yml
- filename: red-sift-bulk-api-openapi.yml
  format: yaml
  label: Red Sift Bulk API
  slug: red-sift-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-bulk-api-openapi.yml
- filename: red-sift-dmarc-aggregate-reporting-api-openapi.yml
  format: yaml
  label: Red Sift DMARC Aggregate Reporting API
  slug: red-sift-dmarc-aggregate-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-dmarc-aggregate-reporting-api-openapi.yml
- filename: red-sift-dmarc-analyst-api-openapi.yml
  format: yaml
  label: Red Sift DMARC Analyst API
  slug: red-sift-dmarc-analyst-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-dmarc-analyst-api-openapi.yml
- filename: red-sift-dmarc-guardian-api-openapi.yml
  format: yaml
  label: Red Sift DMARC Guardian API
  slug: red-sift-dmarc-guardian-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-dmarc-guardian-api-openapi.yml
- filename: red-sift-dns-history-api-openapi.yml
  format: yaml
  label: Red Sift DNS History API
  slug: red-sift-dns-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-dns-history-api-openapi.yml
- filename: red-sift-domains-api-openapi.yml
  format: yaml
  label: Red Sift Domains API
  slug: red-sift-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-domains-api-openapi.yml
- filename: red-sift-dynamic-dkim-api-openapi.yml
  format: yaml
  label: Red Sift Dynamic DKIM API
  slug: red-sift-dynamic-dkim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-dynamic-dkim-api-openapi.yml
- filename: red-sift-dynamic-dmarc-api-openapi.yml
  format: yaml
  label: Red Sift Dynamic DMARC API
  slug: red-sift-dynamic-dmarc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-dynamic-dmarc-api-openapi.yml
- filename: red-sift-dynamic-mta-sts-api-openapi.yml
  format: yaml
  label: Red Sift Dynamic MTA-STS API
  slug: red-sift-dynamic-mta-sts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-dynamic-mta-sts-api-openapi.yml
- filename: red-sift-dynamic-services-api-openapi.yml
  format: yaml
  label: Red Sift Dynamic Services API
  slug: red-sift-dynamic-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-dynamic-services-api-openapi.yml
- filename: red-sift-dynamic-spf-api-openapi.yml
  format: yaml
  label: Red Sift Dynamic SPF API
  slug: red-sift-dynamic-spf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-dynamic-spf-api-openapi.yml
- filename: red-sift-email-sources-api-openapi.yml
  format: yaml
  label: Red Sift Email Sources API
  slug: red-sift-email-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-email-sources-api-openapi.yml
- filename: red-sift-investigate-api-openapi.yml
  format: yaml
  label: Red Sift Investigate API
  slug: red-sift-investigate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-investigate-api-openapi.yml
- filename: red-sift-tags-api-openapi.yml
  format: yaml
  label: Red Sift Tags API
  slug: red-sift-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-tags-api-openapi.yml
- filename: red-sift-tls-reports-api-openapi.yml
  format: yaml
  label: Red Sift TLS Reports API
  slug: red-sift-tls-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-tls-reports-api-openapi.yml
- filename: red-sift-tools-api-openapi.yml
  format: yaml
  label: Red Sift Tools API
  slug: red-sift-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-tools-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 iodef "mailto:operations@redsift.io"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-20'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: redsift.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Jan  4 23:59:59 2027 GMT
  host: redsift.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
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
name: Red Sift Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Red Sift, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Red Sift
provider_slug: red-sift
slug: red-sift-domain-security
source_filename: red-sift-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: redsift.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: redsift.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 iodef \"mailto:operations@redsift.io\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/red-sift/security/red-sift-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Security
- Cybersecurity
- Threat Detection
- Incident Response
- Automation
---
