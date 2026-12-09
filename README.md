# CS 305 Software Security Portfolio

Jasmine Harris | Southern New Hampshire University

## Portfolio artifact

[Artemis Financial Practices for Secure Software Report](./CS305_Project_Two_Practices_for_Secure_Software_Report.docx)

## Client and software requirements

Artemis Financial was the financial services client in this course project. The company needed to protect data sent through its web application and verify that transferred files had not changed. I refactored the Spring Boot application to serve requests over HTTPS and added SHA-256 checksum verification against a trusted reference.

## Vulnerability assessment and the value of secure coding

I did well at connecting the issues I found to specific parts of the application. I reviewed the controller, server configuration, and Maven dependencies and identified an incomplete checksum route, placeholder keystore settings, and outdated components. Secure coding helps protect customer information, reduces the chance of costly incidents and service disruptions, and helps a financial services company maintain customer trust.

## What I found challenging and helpful

The most challenging part was understanding what each security control verified. A matching checksum shows that the file matches the bytes represented by the reference digest. The digest needs to come from a trusted source for that comparison to be meaningful. Working through the vulnerability assessment process flow helped me review the API, configuration, and dependencies systematically.

## Security layers and future assessments

I configured HTTPS with TLS 1.3 and AES-GCM, generated a self-signed certificate for local testing, and kept the private key and keystore password out of the submitted source. I also validated checksum input, limited upload sizes, reduced details in error responses, and updated dependencies. In future projects, I would combine manual review, static analysis, and dependency scanning. I would prioritize fixes based on which components are exposed, the sensitivity of the data, and the likely business impact, then verify each fix with a focused test.

## Verification after refactoring

The Maven build and Spring context test passed, and all 11 live functional checks passed. I compared the application’s SHA-256 result with an independent calculation and used OpenSSL to verify that the server negotiated TLS 1.3. I reran OWASP Dependency-Check against the refactored application, and it reported zero known vulnerabilities in the dependencies it scanned. I reviewed the new source and configuration separately, including how the application validates input, reads uploaded bytes, closes streams, and handles errors.

## Tools and practices I would reuse

I would use Maven and OWASP Dependency-Check for repeatable builds and dependency scans, Java Keytool for local certificate setup, and OpenSSL to confirm what the server negotiates. I would also reuse the JDK’s built-in cryptography, keep secrets out of source control, and document the steps needed to reproduce my test results.

## What I would show an employer

I would share the completed report and walk through the checksum controller, the HTTPS configuration, and my before-and-after reasoning. I would use the functional test results and the dependency scan to show how I verified the changes and what each check covered.
