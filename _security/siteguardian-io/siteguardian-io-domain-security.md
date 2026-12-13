---
api_specs:
- filename: siteguardian-io-openapi-generated.yml
  format: yaml
  label: SiteGuardian API
  slug: siteguardian-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siteguardian-io/openapi/_ae-authored/siteguardian-io-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 iodef "mailto:monitoring@siteguardian.io"
  - 0 issuewild "letsencrypt.org"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: true
  domain: siteguardian.io
  spf: true
hosts:
- cert_expires: Feb 13 22:02:13 2027 GMT
  host: siteguardian.io
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SiteGuardian Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SiteGuardian, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: SiteGuardian
provider_slug: siteguardian-io
slug: siteguardian-io-domain-security
source_filename: siteguardian-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: siteguardian.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 22:02:13 2027 GMT\n  hsts: null\ndomains:\n- domain: siteguardian.io\n  dnssec: true\n  caa:\n  - 0 iodef \"mailto:monitoring@siteguardian.io\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/siteguardian-io/security/siteguardian-io-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Website Security
- Compliance Monitoring
- EU Regulations
- SSL Monitoring
- Accessibility Audit
- Risk Monitoring
---
