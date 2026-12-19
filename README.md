# CS-305
repository for projects of CS 305 
Briefly summarize your client, Artemis Financial, and its software requirements. Who was the client? What issue did the company want you to address?
Artemis Financial is a consulting company that develops individualized financial plans for its customers, including savings, retirement, investments, and insurance. In Project One they needed a vulnerability assessment of their existing web-based software application to identify security risks. In Project Two they wanted to modernize the application by adding a checksum verification step for data integrity and enabling secure communications over HTTPS so client data would be better protected during transfer.

What did you do well when you found your client’s software security vulnerabilities? Why is it important to code securely? What value does software security add to a company’s overall well-being?
In Project One I performed a manual code review and ran the OWASP Dependency-Check tool to identify vulnerabilities in the existing codebase. In Project Two I chose SHA-256 for the checksum requirement instead of a full encryption algorithm, and I confirmed through dependency-check that the new code did not introduce additional vulnerabilities. Coding securely is important because Artemis Financial handles sensitive customer financial data. Weak security can lead to data breaches, regulatory fines, lawsuits, and loss of client trust. Strong software security helps the company protect its customers, meet compliance expectations, and maintain its reputation.

Which part of the vulnerability assessment was challenging or helpful to you?
The manual code review in Project One was helpful for understanding where vulnerabilities existed in the original code. Running dependency-check was also useful, but the older plugin version had trouble downloading updated NVD data, so I had to switch to a newer version with an API key. In Project Two it was helpful to focus the second dependency-check scan only on the code I added so I could confirm I did not introduce new issues.

How did you increase layers of security? In the future, what would you use to assess vulnerabilities and decide which mitigation techniques to use?
I increased layers of security by adding a SHA-256 checksum endpoint so data integrity can be verified and by configuring the server to use HTTPS with a self-signed certificate for local testing. In the future I would continue using dependency-check or similar static analysis tools together with manual code review. I would prioritize mitigation based on severity and whether a vulnerability was introduced by new code or already existed in the original dependencies.

How did you make certain the code and software application were functional and secure? After refactoring the code, how did you check to see whether you introduced new vulnerabilities?
I verified functionality by running the application and confirming that the /hash endpoint returned the correct SHA-256 checksum over HTTPS. After refactoring I ran the OWASP Dependency-Check tool again and reviewed the report to make sure the new checksum code and HTTPS configuration did not introduce any additional known vulnerabilities.

What resources, tools, or coding practices did you use that might be helpful in future assignments or tasks?
I used the Java keytool utility to generate a self-signed certificate, the built-in Java MessageDigest class for SHA-256, and the OWASP Dependency-Check Maven plugin for static testing. Manual code review and focusing dependency-check results on newly added code are practices I would reuse.

Employers sometimes ask for examples of work that you have successfully completed to show your skills, knowledge, and experience. What might you show future employers from this assignment?
I could show the vulnerability assessment report from Project One. It demonstrates the ability to identify vulnerabilities, perform static testing, and document security work well. 
