---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: amazon.com
  spf: true
hosts:
- cert_expires: Apr 26 05:01:14 2027 GMT
  host: docs.aws.amazon.com
  hsts: true
  hsts_max_age: 47304000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Amazon Web Services Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amazon Web Services, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amazon Web Services
provider_slug: amazon-web-services-emea
slug: amazon-web-services-emea-domain-security
source_filename: amazon-web-services-emea-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: docs.aws.amazon.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 26 05:01:14 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\ndomains:\n- domain: amazon.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amazon-web-services-emea/security/amazon-web-services-emea-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cloud
- Infrastructure
- Compute
- Storage
- Artificial Intelligence
---
