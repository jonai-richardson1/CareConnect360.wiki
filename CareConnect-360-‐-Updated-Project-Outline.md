<html>
<body>
<!--StartFragment--><html contenteditable="false"><head><style>
a {
    text-decoration: none;
    color: #464feb;
}
tr th, tr td {
    border: 1px solid #e6e6e6;
}
tr th {
    background-color: #f5f5f5;
}
</style></head><tbody contenteditable="false"><tr><td style="vertical-align:top"><div style="font-family:'Segoe UI';font-size:14px;font-style:normal;font-weight:400;line-height:20px"><h3>A. Introduction</h3>
<p>The increasing integration of technology into healthcare and human services has created opportunities to improve how professionals manage information, coordinate services, and fulfill administrative responsibilities. Social workers, particularly those involved in community-based services and home visits, frequently balance client appointments, documentation, travel, case management, and communication with other service providers. These responsibilities require careful organization, time management, and attention to confidentiality.</p>
<p>CareConnect 360 is a proposed Android mobile application designed to consolidate several essential social work functions into one accessible digital platform. The application will integrate GPS navigation, appointment scheduling, case documentation, client management, and task organization. Its purpose is to reduce the need for social workers to navigate multiple applications while managing their daily responsibilities.</p>
<p>The proposed application also recognizes that convenience should not compromise confidentiality. Because social workers may encounter sensitive personal and health-related information, information security will remain a central consideration throughout the design and development process.</p>
<h3>B. Problem Statement</h3>
<p>Social workers often manage complex caseloads that require accurate documentation, consistent communication, and timely service delivery. When essential responsibilities are distributed across separate technological platforms, professionals may experience unnecessary administrative complexity.</p>
<p>For example, a community-based social worker might use one application to navigate to a client's home, another to manage appointments, and a separate system to document the visit. Although these technologies serve individual purposes, switching between them may complicate daily workflows.</p>
<p>CareConnect 360 seeks to address this challenge by exploring the feasibility of a centralized mobile application that supports multiple professional responsibilities.</p>
<h3>C. Thesis Statement</h3>
<p><strong>The development of CareConnect 360, an integrated Android application combining GPS navigation, appointment scheduling, case documentation, and client management, demonstrates how mobile technology can potentially improve workflow efficiency and organizational effectiveness in social work practice while emphasizing information security, confidentiality, and responsible management of sensitive client information.</strong></p>
<h2>II. Application Development and Technical Framework</h2>
<h3>A. Development Environment</h3>
<p>CareConnect 360 will be developed using Android Studio, an integrated development environment designed for creating Android applications.</p>
<p>The project will use Kotlin as its primary programming language. Kotlin supports modern Android application development and provides features that help developers organize application logic.</p>
<p>Jetpack Compose will be used to design the application's user interface. According to Android Developers (n.d.), Jetpack Compose is Android's recommended modern toolkit for building native user interfaces.</p>
<p>The selection of these technologies will allow the project to demonstrate fundamental mobile application development concepts, including user interface design, navigation, application structure, and user interaction.</p>
<h3>B. Development Technologies</h3>
<p>The proposed technical framework includes the following:</p>
<p><strong>Android Studio:</strong> The primary environment for writing, testing, and managing application code.</p>
<p><strong>Kotlin:</strong> The programming language used to implement application functionality.</p>
<p><strong>Jetpack Compose:</strong> The framework used to create interactive screens and visual components.</p>
<p><strong>Android SDK:</strong> The software development tools used to access Android platform functionality.</p>
<p><strong>GitHub:</strong> The version-control platform used to manage project files, track changes, and publish documentation.</p>
<p><strong>GPS and Mapping Services:</strong> Proposed functionality that will support navigation to scheduled appointments.</p>
<h3>C. Software Development Approach</h3>
<p>The project will follow an incremental development approach.</p>
<p>Rather than attempting to implement every feature simultaneously, the application will be developed through manageable stages.</p>
<p>The initial stage will focus on creating the application structure and basic interface. Later stages will introduce scheduling, documentation, and additional functionality.</p>
<p>This approach is appropriate for an academic project because it allows individual components to be developed, tested, and refined before additional features are introduced.</p>
<h2>III. Proposed Application Features</h2>
<h3>A. Centralized Dashboard</h3>
<p>The dashboard will serve as the application's primary navigation screen.</p>
<p>It will provide access to appointments, client records, documentation, and pending tasks.</p>
<p>The proposed dashboard will include a daily overview to help users identify their immediate responsibilities.</p>
<h3>B. GPS Navigation</h3>
<p>The GPS feature will support social workers who conduct home visits or travel between community locations.</p>
<p>The proposed functionality includes displaying appointment destinations and providing access to navigation services.</p>
<p>Future development may explore route planning and estimated travel times.</p>
<p>Because client addresses may constitute protected health information when associated with healthcare services, the application design must consider how location information is accessed, stored, and shared.</p>
<h3>C. Appointment Scheduling</h3>
<p>The calendar feature will help social workers organize appointments and track scheduled activities.</p>
<p>Proposed functionality includes creating appointments, viewing upcoming visits, and identifying follow-up responsibilities.</p>
<p>The initial prototype will prioritize basic scheduling functionality.</p>
<h3>D. Case Documentation</h3>
<p>The documentation feature will allow users to create structured notes concerning fictional client interactions.</p>
<p>Proposed documentation fields include:</p>
<ol>
<li>Date of service.</li>
<li>Type of appointment.</li>
<li>Purpose of contact.</li>
<li>Observations.</li>
<li>Interventions provided.</li>
<li>Follow-up recommendations.</li>
</ol>
<p>The long-term goal is to support consistent documentation while reducing unnecessary administrative complexity.</p>
<h3>E. Client Management</h3>
<p>The client management feature will organize essential case information in a centralized location.</p>
<p>During academic development, all client profiles will contain fictional information.</p>
<p>Future versions may explore secure access controls and integration with authorized case management systems.</p>
<h3>F. Notifications and Task Management</h3>
<p>The application may eventually provide reminders concerning upcoming appointments, outstanding documentation, and follow-up activities.</p>
<p>These features are intended to support time management and improve daily organization.</p>
<h2>IV. HIPAA and Information Security Considerations</h2>
<h3>A. Importance of Information Security</h3>
<p>Information security is a fundamental consideration in the proposed development of CareConnect 360.</p>
<p>Social work professionals may encounter confidential information concerning medical conditions, mental health, family circumstances, and other sensitive personal matters.</p>
<p>Unauthorized access, disclosure, or modification of such information can create significant privacy and security concerns.</p>
<p>The U.S. Department of Health and Human Services (n.d.) explains that the HIPAA Security Rule establishes requirements for protecting electronic protected health information through administrative, physical, and technical safeguards.</p>
<h3>B. Confidentiality, Integrity, and Availability</h3>
<p>The proposed security framework will consider three fundamental information security principles.</p>
<p><strong>Confidentiality:</strong> Ensuring that sensitive information is accessible only to authorized individuals.</p>
<p><strong>Integrity:</strong> Protecting information against unauthorized modification or destruction.</p>
<p><strong>Availability:</strong> Ensuring that authorized users can access necessary information when required.</p>
<p>These principles provide a foundation for evaluating security requirements during application development.</p>
<h3>C. Proposed Security Controls</h3>
<p>CareConnect 360 will consider the following security mechanisms:</p>
<p><strong>User Authentication:</strong> Requiring users to verify their identity before accessing protected functionality.</p>
<p><strong>Role-Based Access Control:</strong> Restricting access according to authorized responsibilities.</p>
<p><strong>Encryption:</strong> Protecting sensitive information during storage and transmission.</p>
<p><strong>Session Management:</strong> Reducing unauthorized access when a device is left unattended.</p>
<p><strong>Audit Logging:</strong> Maintaining records of access and important system activities.</p>
<p><strong>Secure Communication:</strong> Protecting information transmitted between the application and any future backend services.</p>
<h3>D. HIPAA Compliance Considerations</h3>
<p>Although CareConnect 360 will incorporate security-conscious design principles, the academic prototype will not be represented as a HIPAA-compliant production application.</p>
<p>HIPAA compliance requires more than implementing individual technical controls. It may also involve organizational policies, risk assessments, appropriate agreements with service providers, workforce procedures, and ongoing security management.</p>
<p>The project will therefore use fictional client information throughout development and testing.</p>
<p>This approach allows application functionality to be evaluated without introducing actual patient information into an unapproved environment.</p>
<h2>V. Week 4 Project Changes and Updates</h2>
<h3>A. Purpose of the Update</h3>
<p>The Week 4 project activity focuses on refining the application outline, organizing development priorities, and establishing a version-control process.</p>
<p>The project documentation now provides a more detailed explanation of the proposed application architecture, functionality, and security considerations.</p>
<h3>B. Current Documentation Updates</h3>
<p>The Week 4 documentation addresses the following areas:</p>
<p><strong>1. Project Scope</strong></p>
<p>The application concept has been organized around a centralized social work management platform.</p>
<p><strong>2. Technical Framework</strong></p>
<p>Android Studio, Kotlin, and Jetpack Compose have been identified as the proposed development technologies.</p>
<p><strong>3. Feature Prioritization</strong></p>
<p>The application features have been organized into core functions and potential future enhancements.</p>
<p><strong>4. Security Planning</strong></p>
<p>The outline includes consideration of HIPAA, confidentiality, access controls, and information protection.</p>
<p><strong>5. Version Management</strong></p>
<p>A version changelog has been established to document project stages and planned improvements.</p>
<p><strong>6. GitHub Documentation</strong></p>
<p>A GitHub repository has been created, and the README has been updated to describe the project.</p>
<h3>C. Significance of the Updates</h3>
<p>These updates establish a clearer development direction and provide a foundation for future implementation.</p>
<p>They also demonstrate the importance of maintaining organized documentation throughout the software development lifecycle.</p>
<p><em>Note: The exact changes from Weeks 1–3 should be verified against the previously submitted outlines before final submission.</em></p>
<h2>VI. Version Changelog</h2>
<p>The version changelog documents the project's development history and planned progression.</p>
<div class="___t560gm0 f1cj1034 ftgm304 f1oy3dpc fm6nont f48hbct" role="group" aria-label="Table" data-stable-ignore="true" tabindex="-1" data-tabster="{&quot;restorer&quot;:{&quot;type&quot;:1}}" aria-expanded="false">




















































<div class="___1dmoc29 f10pi13n ftgm304 f1enuhaj fdclmfp f1nbblvp fat0sn4 f1ov4xf1 fekwl8i f1lmfglv f1oz7aqm f1abmfm4 f1w619qj f16h0jq8" role="group" aria-label="Table content">
Version | Project Stage | Description | Status
-- | -- | -- | --
0.1 | Initial Planning | Establish the application concept, intended audience, and primary objectives. | Historical stage to verify
0.2 | Requirements Planning | Identify proposed features and preliminary technical requirements. | Historical stage to verify
0.3 | Week 4 Documentation | Refine the outline, expand security planning, and update the GitHub README. | Current
0.4 | Interface Development | Create the Android project interface and dashboard navigation. | Planned
0.5 | Functional Development | Develop basic scheduling and documentation components. | Planned
0.6 | Week 7 Milestone | Publish available source code and update the README to reflect actual functionality. | Planned
1.0 | Module 8 Submission | Complete prototype testing, documentation, and final project submission. | Planned

</div></div>
<h3>Version Management Strategy</h3>
<p>GitHub will be used to track project modifications and maintain documentation.</p>
<p>Each significant update will include a descriptive commit message identifying the changes.</p>
<p>The README will be updated as new functionality is implemented.</p>
<p>This process will support transparency, organization, and accountability throughout development.</p>
<h2>VII. Development Timeline</h2>
<h3>Week 4: Project Documentation</h3>
<p>The immediate objective is to finalize the updated outline, document application requirements, and publish project information through GitHub.</p>
<h3>Week 5: Initial Application Development</h3>
<p>Development will focus on establishing the Android Studio project structure and creating the initial user interface.</p>
<p>Planned activities include designing the welcome screen, dashboard, and basic navigation.</p>
<h3>Week 6: Core Functionality</h3>
<p>The next stage will focus on selected application features.</p>
<p>Development priorities may include appointment scheduling, fictional client profiles, and structured documentation forms.</p>
<h3>Week 7: GitHub Code Submission</h3>
<p>By the end of Week 7, available application source code will be committed and pushed to the GitHub Classroom repository or another repository approved by the instructor.</p>
<p>The README will be updated to accurately describe implemented functionality, remaining limitations, and development progress.</p>
<h3>Module 8: Final Project Submission</h3>
<p>The final stage will focus on testing, troubleshooting, documentation review, and preparation of the academic prototype for submission.</p>
<p>The completed project will demonstrate the functionality achieved within the course timeline.</p>
<h2>VIII. Testing and Evaluation</h2>
<h3>A. Functional Testing</h3>
<p>Functional testing will determine whether the application's implemented features perform as intended.</p>
<p>Proposed tests include:</p>
<ol>
<li>Confirming that the application launches successfully.</li>
<li>Verifying navigation between screens.</li>
<li>Testing appointment creation and display.</li>
<li>Checking case documentation input.</li>
<li>Confirming that fictional client information displays correctly.</li>
</ol>
<h3>B. Usability Testing</h3>
<p>Usability testing will evaluate whether the interface is understandable and easy to navigate.</p>
<p>Particular attention will be given to screen organization, button labels, navigation consistency, and the number of steps required to complete common tasks.</p>
<h3>C. Security Evaluation</h3>
<p>The academic prototype will be reviewed for potential privacy and security concerns.</p>
<p>This evaluation will include consideration of data handling, unnecessary permissions, and exposure of fictional client information.</p>
<p>Because the project is not a production healthcare application, testing will not constitute formal HIPAA certification or compliance validation.</p>
<h3>D. Success Criteria</h3>
<p>The project will be considered successful if the final prototype demonstrates the implemented core functions, operates reliably during testing, and includes accurate documentation of its capabilities and limitations.</p>
<p>The evaluation will also consider whether the project demonstrates an understanding of Android development principles and responsible information management.</p>
<h2>IX. Conclusion</h2>
<p>CareConnect 360 represents an opportunity to explore the intersection of mobile application development, social work practice, and information security.</p>
<p>The proposed application seeks to consolidate essential responsibilities such as appointment scheduling, GPS navigation, case documentation, and client management into a centralized digital platform.</p>
<p>The Week 4 project update establishes a clearer technical framework, identifies development priorities, and incorporates important privacy and security considerations.</p>
<p>Through incremental development, structured testing, and GitHub-based version management, the project will progress toward a functional academic prototype.</p>
<p>Although the initial application will have limitations, CareConnect 360 provides a foundation for exploring how technology can support social workers in managing professional responsibilities while respecting the confidentiality of client information.</p>
<h2>X. References</h2>
<p>Android Developers. (n.d.). <em>Get started with Jetpack Compose</em>. Google. https://developer.android.com/develop/ui/compose/documentation</p>
<p>Android Developers. (n.d.). <em>Security checklist</em>. Google. https://developer.android.com/privacy-and-security/security-tips</p>
<p>GitHub Docs. (n.d.). <em>Hello World</em>. GitHub. https://docs.github.com/en/get-started/start-your-journey/hello-world</p>
<p>GitHub Docs. (n.d.). <em>About wikis</em>. GitHub. https://docs.github.com/en/communities/documenting-your-project-with-wikis/about-wikis</p>
<p>U.S. Department of Health and Human Services. (n.d.). <em>Summary of the HIPAA Security Rule</em>. https://www.hhs.gov/hipaa/for-professionals/security/laws-regulations/index.html</p></div></td></tr><tr></tr></tbody></html><!--EndFragment-->
</body>
</html>