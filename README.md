# OWASP Juice Shop: Local Web Application Reconnaissance

![Type](https://img.shields.io/badge/type-reconnaissance-blue)
![Target](https://img.shields.io/badge/target-OWASP%20Juice%20Shop-orange)
![Scope](https://img.shields.io/badge/scope-local%20lab%20only-green)
![Exploitation](https://img.shields.io/badge/exploitation-none%20claimed-lightgrey)

## Table of Contents

- [Overview](#overview)
- [Assessment Report](#assessment-report)
- [Objective](#objective)
- [Scope and Environment](#scope-and-environment)
- [Tools Used](#tools-used)
- [Methodology](#methodology)
- [Findings](#findings)
  - [1. Network and Service Discovery](#1-network-and-service-discovery)
  - [2. Technology Fingerprinting](#2-technology-fingerprinting)
  - [3. HTTP Response Header Analysis](#3-http-response-header-analysis)
  - [4. HTTP Method Enumeration](#4-http-method-enumeration)
  - [5. Content and Path Discovery](#5-content-and-path-discovery)
  - [6. Web Application Crawling](#6-web-application-crawling)
- [Potential Attack Surface](#potential-attack-surface)
- [Assessment Limitations](#assessment-limitations)
- [Reproduction](#reproduction)
- [Repository Structure](#repository-structure)
- [Conclusion](#conclusion)

## Overview

This repository documents a local web application reconnaissance assessment conducted against OWASP Juice Shop, an intentionally vulnerable web application designed for security testing and education.

The assessment focused on identifying exposed services, fingerprinting application technologies, examining HTTP response headers, enumerating HTTP methods, discovering accessible paths, and mapping application resources.

The exercise demonstrates a structured reconnaissance workflow using commonly available security tools, with emphasis on evidence collection, manual verification, and accurate interpretation of results.

No successful exploitation or confirmed vulnerability discovery is claimed in this assessment.

## Assessment Report

The accompanying PDF report contains the detailed documentation of the reconnaissance assessment, including methodology, observations, and supporting evidence.

[View the Reconnaissance Assessment Report](Juice_Shop_Reconnaissance_Report_Final.pdf)

## Objective

The primary objectives were to:

- Identify exposed network services.
- Determine the technologies used by the target application.
- Examine HTTP response headers and advertised methods.
- Discover accessible application paths and resources.
- Crawl the application to identify additional endpoints and resources.
- Document potential areas requiring further security assessment.

## Scope and Environment

| Item | Description |
|---|---|
| Target | OWASP Juice Shop |
| Target URL | `http://127.0.0.1:42000` |
| Target Host | `127.0.0.1` |
| Environment | Local testing lab |
| Application Runtime | Docker |
| Assessment Type | Web application reconnaissance |
| Exploitation | Not performed or claimed |

All testing was conducted against a locally hosted OWASP Juice Shop instance. No external systems or production applications were included in the assessment.

## Tools Used

| Tool | Purpose |
|---|---|
| Nmap | Network and service discovery |
| WhatWeb | Web technology fingerprinting |
| cURL | HTTP header and method analysis |
| ffuf | Content and path discovery |
| OWASP ZAP | Application crawling using the Modern Spider |

## Methodology

The assessment followed a reconnaissance workflow consisting of:

1. Network and service discovery.
2. Web technology fingerprinting.
3. HTTP response header analysis.
4. HTTP method enumeration.
5. Content and path discovery.
6. Application crawling.

The results from automated tools were reviewed alongside manual HTTP requests to improve the accuracy of observations.

## Findings

### 1. Network and Service Discovery

Nmap was used to examine the target host and identify exposed services.

**Command:**

```bash
nmap -sV -p 42000 127.0.0.1
```

**Observation:**

- TCP port `42000` was identified as open.
- Nmap's service fingerprinting did not conclusively identify the application service.
- Manual HTTP requests confirmed that the port was serving the Juice Shop web application.

This demonstrates that an open port and a confirmed application identity are separate findings.

### 2. Technology Fingerprinting

WhatWeb was used to identify technologies and frameworks exposed by the web application.

**Command:**

```bash
whatweb http://127.0.0.1:42000
```

**Observed technologies and indicators included:**

- OWASP Juice Shop
- HTML5
- jQuery 2.2.4
- JavaScript modules

The application was also observed running through a Node.js process within the local environment.

Technology fingerprinting provides useful context for subsequent assessment, but does not independently establish the presence of vulnerabilities.

### 3. HTTP Response Header Analysis

cURL was used to inspect the HTTP response headers returned by the application.

**Command:**

```bash
curl -I http://127.0.0.1:42000
```

**Observed headers included:**

| Header | Observed Value |
|---|---|
| `Access-Control-Allow-Origin` | `*` |
| `X-Frame-Options` | `SAMEORIGIN` |
| `X-Content-Type-Options` | `nosniff` |
| `Feature-Policy` | `payment 'self'` |
| `X-Recruiting` | `/#/jobs` |

**Observations:**

- The application returned a wildcard CORS origin value.
- `X-Frame-Options: SAMEORIGIN` was present.
- `X-Content-Type-Options: nosniff` was present.
- A legacy `Feature-Policy` header was observed.
- The custom `X-Recruiting` header referenced an application route.

The presence of a wildcard CORS header does not by itself establish an exploitable CORS vulnerability. Its impact depends on the application's resources, credentials, and actual cross-origin behavior.

Similarly, the custom header referencing a route is an observation, not proof of information disclosure.

### 4. HTTP Method Enumeration

An HTTP `OPTIONS` request was sent to the application root to inspect the methods advertised by the server.

**Command:**

```bash
curl -i -X OPTIONS http://127.0.0.1:42000
```

**Observation:**

The server returned:

- HTTP status: `204 No Content`
- An `Allow` header advertising:
  - GET
  - HEAD
  - PUT
  - PATCH
  - POST
  - DELETE

These methods were advertised for the requested root resource.

This result does not confirm that every listed method is supported by every application endpoint or that the methods can perform unauthorized actions.

Further endpoint-specific testing would be required to establish their actual behavior and security impact.

### 5. Content and Path Discovery

ffuf was used to identify accessible paths and resources within the application.

**Command:**

```bash
ffuf -u http://127.0.0.1:42000/FUZZ \
-w /usr/share/wordlists/dirb/common.txt \
-fs 75055 -ac
```

The `-fs 75055` option filtered responses matching the observed SPA fallback response size, while `-ac` enabled automatic calibration.

**Observed paths included:**

| Path | HTTP Status | Response Size | Observation |
|---|---:|---:|---|
| `/ftp` | 200 | 10,604 bytes | Accessible response |
| `/promotion` | 200 | 6,586 bytes | Accessible response |
| `/robots.txt` | 200 | 28 bytes | Robots file |
| `/assets` | 301 | 156 bytes | Redirect response |
| `/api` | 500 | ~3,189 bytes | Server error response |
| `/rest` | 500 | ~3,189 bytes | Server error response |
| `/video` | 200 | 10,075,518 bytes | Large response |
| `/Video` | 200 | 10,075,518 bytes | Large response |

Additional server error responses were also observed during enumeration.

**Observations:**

- Several application paths returned successful HTTP responses.
- `/assets` returned a redirect, but the redirect destination was not independently validated.
- `/api` and `/rest` returned HTTP 500 responses. Their underlying causes were not investigated.
- `/video` and `/Video` returned unusually large responses.
- Response status codes and sizes were used as discovery indicators, not as proof that a resource was vulnerable.

### 6. Web Application Crawling

OWASP ZAP's Modern Spider was used to crawl the application and identify additional resources and paths.

**Discovered resources included:**

- `/api`
- `/rest`
- `/ftp`
- `/var`
- `/socket.io`
- JavaScript and CSS resources
- Font and static asset resources
- `robots.txt`
- Sitemap-related resources
- Application flags and other static resources

The crawling process helped expand the list of application resources identified during directory and path enumeration.

The Modern Spider was used for crawling and resource discovery. This should not be confused with an active vulnerability scan.

## Potential Attack Surface

The reconnaissance results identified several areas that could be investigated further during an authorized security assessment.

| Area | Reason for Further Investigation |
|---|---|
| API endpoints | Authentication, authorization, and input validation |
| `/ftp` | File access controls and resource exposure |
| `/socket.io` | Connection authentication and access controls |
| Static resources | Information exposure and client-side application details |
| CORS configuration | Cross-origin access behavior and credential handling |
| HTTP methods | Endpoint-specific method support and access controls |
| Server error responses | Possible error-handling or information-disclosure issues |
| `robots.txt` and sitemap | Additional application paths and resource references |

These are potential assessment areas, not confirmed vulnerabilities.

## Assessment Limitations

The assessment was limited to reconnaissance and initial observation. The following limitations should be considered:

- A complete inventory of API endpoints was not established.
- Not every discovered path was manually inspected.
- The redirect destination returned by `/assets` was not independently validated.
- The contents of `robots.txt` and sitemap-related resources were not fully documented.
- Authentication and authorization behavior for Socket.IO was not investigated.
- The security impact of the wildcard CORS configuration was not established.
- The causes of the HTTP 500 responses from `/api` and `/rest` were not investigated.
- The `/var` resource discovered during crawling was not independently validated.
- The ffuf response-size filter was based on the observed SPA fallback size; it was not a byte-for-byte content identity check.
- No exploitation or comprehensive vulnerability validation was performed.

These limitations define the boundaries of the conclusions that can reasonably be drawn from this assessment.

## Reproduction

The following steps can be used to deploy a local OWASP Juice Shop instance and reproduce the reconnaissance workflow.

### 1. Remove an Existing Container

If a previous Juice Shop container already exists, remove it before creating a new one:

```bash
docker rm -f juice-shop
```

This prevents container name conflicts. The command also removes a stopped container with the same name.

### 2. Start OWASP Juice Shop

```bash
docker run -d --name juice-shop -p 127.0.0.1:42000:3000 bkimminich/juice-shop
```

The port mapping binds the application to `127.0.0.1` on host port `42000`, forwarding traffic to port `3000` inside the container.

### 3. Verify Application Availability

```bash
docker ps
```

Confirm that the container is running, then send an HTTP request:

```bash
curl -I http://127.0.0.1:42000
```

### 4. Perform Network and Service Discovery

```bash
nmap -sV -p 42000 127.0.0.1
```

### 5. Identify Web Technologies

```bash
whatweb http://127.0.0.1:42000
```

### 6. Inspect HTTP Response Headers

```bash
curl -I http://127.0.0.1:42000
```

### 7. Enumerate HTTP Methods

```bash
curl -i -X OPTIONS http://127.0.0.1:42000
```

### 8. Discover Application Paths

```bash
ffuf -u http://127.0.0.1:42000/FUZZ \
-w /usr/share/wordlists/dirb/common.txt \
-fs 75055 -ac
```

### 9. Crawl the Application

Configure OWASP ZAP to target:

```text
http://127.0.0.1:42000
```

Use the Modern Spider to discover application paths and resources.

**Note:** On Linux systems, Docker commands may require `sudo` if the current user does not have permission to access the Docker daemon. If host port `42000` is already occupied by another process or container, resolve that conflict before starting Juice Shop.

## Repository Structure

```text
owasp-juice-shop-recon/
├── README.md
└── report/
    └── reconnaissance-report.pdf
```

## Conclusion

This assessment demonstrated a structured approach to local web application reconnaissance using Nmap, WhatWeb, cURL, ffuf, and OWASP ZAP.

The exercise identified an exposed web service, fingerprinted application technologies, examined HTTP response headers and advertised methods, discovered accessible paths, and mapped additional application resources through crawling.

An important part of the assessment was distinguishing observed behavior from confirmed security weaknesses. Findings such as wildcard CORS configuration, server error responses, and advertised HTTP methods require further investigation before their security impact can be established.

The assessment provides a foundation for subsequent controlled security testing, with emphasis on evidence-based analysis, accurate reporting, and responsible testing within an authorized environment.

---
