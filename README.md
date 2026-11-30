# AWS Geo-Restricted E-Commerce Website

## Project Overview
This project demonstrates the deployment of a static e-commerce storefront on Amazon EC2, delivered through Amazon CloudFront and protected using AWS Web Application Firewall (WAF).

The website is configured to allow access from selected countries in Africa and Asia while blocking requests from other geographical locations.

## Objectives
- Deploy a web application on Amazon EC2.
- Configure Apache HTTP Server.
- Deploy a website through Amazon CloudFront.
- Implement geographical access restrictions using AWS WAF.
- Restrict direct access to the EC2 origin.
- Test access using VPN connections from different countries.
- Document the deployment and security configurations.

## AWS Services Used
- Amazon EC2 — Web server hosting.
- Amazon CloudFront — Content delivery and public entry point.
- AWS WAF — Geographic access control.
- Amazon VPC — Networking infrastructure.
- EC2 Security Groups — Origin traffic restriction.
- AWS Certificate Manager — Explored during HTTPS configuration.

## Architecture
Visitor → CloudFront → AWS WAF → EC2 Security Group → Apache Web Server → Website

Route 53 and a custom domain were excluded due to budget limitations.

## Security Implementation
- AWS WAF Geo Match rules configured to allow selected countries in Africa and Asia.
- Default WAF action configured to block requests that do not match the allow rules.
- EC2 HTTP inbound traffic restricted using the CloudFront origin-facing managed prefix list.
- Direct EC2 access restricted.
- SSH access restricted to the administrator's IP address.

## Testing
| Test | Expected result | Result |
|---|---|---|
| Kenya | Allowed | Tested |
| United States | Blocked | 403 Forbidden |
| Asian country | Allowed | Tested |
| Direct EC2 access | Restricted | Tested |
| CloudFront access | Website accessible | Tested |

## Limitations
- No custom domain was purchased.
- The storefront is a static front-end prototype.
- No payment processing or backend e-commerce functionality was implemented.
- VPN geolocation testing depends on VPN server availability and IP geolocation accuracy.

## Learning Outcomes
- EC2 provisioning and administration.
- Apache web server deployment.
- CloudFront distribution configuration.
- AWS WAF geographic filtering.
- Security group configuration.
- Origin security and access restriction.
- VPN-based geographic testing.
- Cloud infrastructure troubleshooting.


