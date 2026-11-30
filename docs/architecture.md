# GeoShop AWS Architecture

## 1. Project Architecture Overview

GeoShop is a static e-commerce storefront hosted on Amazon EC2 and delivered through Amazon CloudFront. AWS WAF is used to enforce geographical access restrictions, allowing traffic from selected countries in Africa and Asia while blocking traffic from other locations.

The EC2 origin is protected using a security group that permits HTTP traffic from the CloudFront origin-facing managed prefix list, reducing the risk of direct origin access.

## 2. Architecture Diagram

```mermaid
flowchart TD
    A[Website Visitor] --> B[Amazon CloudFront]
    B --> C[AWS WAF Geo Match Rules]
    C -->|Allowed| D[EC2 Security Group]
    D --> E[Amazon EC2]
    E --> F[Apache HTTP Server]
    F --> G[GeoShop Static Website]

    C -->|Blocked| H[403 Forbidden]
```

## 3. Architecture Components

### Amazon EC2
An Amazon Linux 2023 EC2 instance was provisioned in the Mumbai region (ap-south-1).

The instance hosts the GeoShop static website and runs Apache HTTP Server.

### Apache HTTP Server
Apache was installed, configured and enabled on the EC2 instance to serve the storefront files.

Website files are hosted under:

`/var/www/html/`

### Amazon CloudFront
CloudFront acts as the public-facing content delivery layer for the website.

The distribution provides the CloudFront domain name and supports HTTPS using the default CloudFront certificate.

### AWS WAF
AWS WAF is associated with the CloudFront distribution.

Geo Match rules permit requests originating from selected African and Asian countries. The Web ACL default action is Block.

### EC2 Security Group
The EC2 security group restricts inbound HTTP traffic to the AWS-managed CloudFront origin-facing prefix list.

This helps prevent direct access to the website through the EC2 public IP.

## 4. Traffic Flow

1. A visitor accesses the GeoShop CloudFront URL.
2. CloudFront receives the request.
3. AWS WAF evaluates the request's geographic origin.
4. If the request matches an allowed country, it proceeds.
5. CloudFront forwards the request to the EC2 origin.
6. The EC2 security group permits HTTP traffic from CloudFront's origin-facing network.
7. Apache serves the storefront content.
8. Requests from countries that do not match the allow rules are blocked by AWS WAF.

## 5. Geographic Access Policy

| Region | Policy |
|---|---|
| Africa | Allowed countries |
| Asia | Allowed countries |
| Other regions | Blocked by default |

The geographic restriction is implemented through AWS WAF Geo Match rules using country codes.

## 6. Security Measures

- Geographic access control using AWS WAF.
- Default WAF action configured to Block.
- EC2 origin traffic restricted using the CloudFront origin-facing managed prefix list.
- SSH access restricted to the administrator's IP address.
- HTTPS delivery through CloudFront.

## 7. Testing

| Test | Expected outcome |
|---|---|
| United States VPN | Blocked (403 Forbidden) |
| Kenya | Allowed |
| Asian VPN location | Allowed |
| Direct EC2 public IP | Restricted |
| CloudFront URL | Website accessible |

## 8. Limitations

- No custom domain was purchased due to budget constraints.
- The website is a static front-end prototype.
- No database or payment gateway was implemented.
- VPN-based testing depends on VPN availability and IP geolocation accuracy.

## 9. AWS Services

- Amazon EC2
- Amazon CloudFront
- AWS WAF
- Amazon VPC
- EC2 Security Groups
- AWS Certificate Manager (explored)

## 10. Project Purpose

This project was developed as a hands-on AWS cloud infrastructure learning project to demonstrate web hosting, CDN configuration, geographic access control, origin security and cloud troubleshooting.
