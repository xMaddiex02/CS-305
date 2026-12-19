# CS-305 README - Artemis Financial Practices for Secure Software Report**

**Reflection**

**1. Briefly summarize your client and its software requirements. Who was the client? What issue did the company want you to address?**

My client was Artemis Financial, a financial services company that needed improvements to the security of its software application. The company wanted to protect sensitive information, secure communications, and ensure that information was not altered or compromised. My responsibility was to review the application and implement security improvements that would help protect its data.

**2. What did you do well when you found your client's software security vulnerabilities? Why is it important to code securely? What value does software security add to a company's overall well-being?**

I did well identifying security concerns and applying appropriate security practices to improve the application. I implemented SHA-256 hashing to verify data integrity, configured HTTPS to protect information during transmission, and used OWASP Dependency-Check to identify vulnerable third-party dependencies. Coding securely is important because it helps protect sensitive information and reduces the risk of security breaches. Software security also helps a company maintain customer trust, protect its reputation, and avoid costly security incidents.

**3. Which part of the vulnerability assessment was challenging or helpful to you?**

One of the most helpful parts of the project was using OWASP Dependency-Check to identify vulnerabilities in the application's dependencies. The scan identified 49 dependencies, including 16 vulnerable dependencies and 295 reported vulnerabilities. This helped me understand how third-party libraries can introduce security risks and why it is important to regularly check for outdated or vulnerable dependencies. One of the more challenging parts of the project was establishing a secure connection using HTTPS. I had to configure the application to use a certificate and verify that the connection was working properly. This helped me better understand how secure connections protect information being transmitted between the browser and the application.

**4. How did you increase layers of security? In the future, what would you use to assess vulnerabilities and decide which mitigation techniques to use?**

I increased security by implementing multiple layers of protection. HTTPS helps protect information while it is being transmitted, SHA-256 hashing helps verify data integrity, and AES-256-GCM was my recommended encryption approach for protecting archived information. I also used OWASP Dependency-Check to identify known vulnerabilities in third-party libraries. In the future, I would continue using vulnerability scanning tools, code reviews, and security testing to identify risks. I would prioritize vulnerabilities based on their severity and determine the appropriate mitigation based on the potential impact.

**5. How did you make certain the code and software application were functional and secure? After refactoring the code, how did you check to see whether you introduced new vulnerabilities?**

I tested the application after making the security improvements to make sure it continued to function correctly. I reviewed the refactored code, verified that the application executed without errors, and used OWASP Dependency-Check to scan its dependencies. I also verified the application's secure communication through HTTPS and used SHA-256 hashing to support data integrity. These steps helped me evaluate the application's functionality and identify additional security concerns.

**6. What resources, tools, or coding practices did you use that might be helpful in future assignments or tasks?**

Some of the tools and practices I used were Java, Spring Boot, HTTPS, SHA-256 hashing, AES-256-GCM encryption recommendations, and OWASP Dependency-Check. I also used code reviews, dependency scanning, functional testing, and secure coding practices. These resources will be helpful in future projects because they provide ways to identify vulnerabilities, protect information, and verify that applications work as expected.

**7. Employers sometimes ask for examples of work that you have successfully completed to show your skills, knowledge, and experience. What might you show future employers from this assignment?**

I would show future employers my completed Artemis Financial Practices for Secure Software Report. It demonstrates my ability to review software security, implement security improvements, configure HTTPS, use hashing to verify data integrity, and perform dependency vulnerability scans. I would also include the screenshots documenting my work and testing results. This project demonstrates my understanding of secure software development and my ability to apply security practices to an actual software application.
