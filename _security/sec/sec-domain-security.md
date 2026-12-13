---
api_specs:
- filename: sec-company-concept-api-openapi.yml
  format: yaml
  label: SEC EDGAR Company Concept API
  slug: sec-company-concept-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sec/openapi/sec-company-concept-api-openapi.yml
- filename: sec-company-facts-api-openapi.yml
  format: yaml
  label: SEC EDGAR Company Facts API
  slug: sec-company-facts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sec/openapi/sec-company-facts-api-openapi.yml
- filename: sec-edgar-operational-status-api-api-openapi.yml
  format: yaml
  label: SEC EDGAR Operational Status API
  slug: sec-edgar-operational-status-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sec/openapi/sec-edgar-operational-status-api-api-openapi.yml
- filename: sec-filer-management-api-api-openapi.yml
  format: yaml
  label: SEC EDGAR Filer Management API
  slug: sec-filer-management-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sec/openapi/sec-filer-management-api-api-openapi.yml
- filename: sec-frames-api-openapi.yml
  format: yaml
  label: SEC EDGAR Frames API
  slug: sec-frames-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sec/openapi/sec-frames-api-openapi.yml
- filename: sec-search-api-openapi.yml
  format: yaml
  label: SEC EDGAR Search API
  slug: sec-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sec/openapi/sec-search-api-openapi.yml
- filename: sec-submission-api-api-openapi.yml
  format: yaml
  label: SEC EDGAR Submission API
  slug: sec-submission-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sec/openapi/sec-submission-api-api-openapi.yml
- filename: sec-submission-status-api-api-openapi.yml
  format: yaml
  label: SEC EDGAR Submission Status API
  slug: sec-submission-status-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sec/openapi/sec-submission-status-api-api-openapi.yml
- filename: sec-submissions-api-openapi.yml
  format: yaml
  label: SEC EDGAR Submissions API
  slug: sec-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sec/openapi/sec-submissions-api-openapi.yml
- filename: sec-full-text-search-api-openapi.yml
  format: yaml
  label: SEC EDGAR Full-Text Search API
  slug: sec-full-text-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sec/openapi/sec-full-text-search-api-openapi.yml
- filename: sec-xbrl-api-openapi.yml
  format: yaml
  label: SEC EDGAR XBRL API
  slug: sec-xbrl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sec/openapi/sec-xbrl-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild ";"
  - 0 issue "letsencrypt.org"
  - 0 issue "digicert.com"
  - 0 issue "entrust.net"
  - 0 iodef "mailto:CAIssues@sec.gov"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: true
  domain: sec.gov
  spf: true
hosts:
- cert_expires: Apr 29 23:59:59 2027 GMT
  host: www.sec.gov
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  1 23:59:59 2027 GMT
  host: data.sec.gov
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr 29 23:59:59 2027 GMT
  host: api.edgarfiling.sec.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SEC EDGAR Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SEC EDGAR, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: SEC EDGAR
provider_slug: sec
slug: sec-domain-security
source_filename: sec-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sec.gov\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 29 23:59:59 2027 GMT\n  hsts: null\n- host: data.sec.gov\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 23:59:59 2027 GMT\n  hsts: null\n- host: api.edgarfiling.sec.gov\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 29 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sec.gov\n  dnssec: true\n  caa:\n  - 0 issuewild \";\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"entrust.net\"\n  - 0 iodef \"mailto:CAIssues@sec.gov\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sec/security/sec-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Financial Data
- SEC
- EDGAR
- Public Company Filings
- XBRL
- Regulatory
- Government
- Financial Reporting
- Company Submissions
- Securities
- Government Data
---
