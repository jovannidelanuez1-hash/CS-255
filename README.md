CS-255 Portfolio – DriverPass System Analysis and Design

Project Summary

  The DriverPass project focused on designing a cloud-hosted, web-based system for a driving instruction business. The client, DriverPass, wanted to help customers prepare for DMV driving tests through online classes, practice exams, and on-the-road driving instruction. The proposed system supports customer registration, training package selection, lesson reservations, online test progress, employee account administration, reporting, and DMV update notifications.

  The system also needed to support the different responsibilities of customers, the secretary, the owner, and the IT officer. For example, customers can select packages and request lessons, while the secretary can manage customer records and appointments for people who call or visit the office. The owner needs access to business information and reports, and the IT officer needs account-management capabilities.

What I Did Particularly Well

  I did particularly well at translating the client's interview information into organized requirements and system models. In the business requirements document, I separated functional requirements from nonfunctional requirements and described the needs for performance, platform support, accuracy, adaptability, security, and the user interface. I also identified important business rules, such as scheduling lessons in two-hour blocks, associating reservations with a customer, driver, and vehicle, and preventing overlapping driver or vehicle assignments.

  In the system design document, I used several UML diagrams to communicate how the proposed system would work. The use case diagram identifies the major services and participating roles. The activity diagrams show customer registration and package selection, as well as the process for scheduling a driving lesson. The sequence diagram explains the communication involved in a lesson reservation, including the DriverPass web system, reservation service, schedule database, and notification service. The class diagram identifies important records such as users, customers, employees, training packages, reservations, drivers, vehicles, test results, lesson comments, activity logs, and DMV updates.

What I Would Revise

  If I could revise one part of my work, I would expand the explanations that connect the business requirements to the system design. I would create a clearer requirement-to-diagram mapping so that a reader could quickly see where each important requirement is represented. For example, I would explicitly connect the requirement for two-hour lessons and driver and vehicle availability checks to the lesson-scheduling activity diagram and sequence diagram. I would also add more detail about how exceptions are handled, such as a requested time being unavailable or a reservation needing to be changed or canceled. This would make the design easier for developers and stakeholders to review.

Interpreting and Implementing User Needs

  I interpreted the user's needs by reviewing the DriverPass interview information and identifying the tasks each type of user needed to complete. Customers needed to register, select an active training package, request or manage lessons, and access online classes and practice tests when those services were included in their package. The secretary needed to enter customer information and manage reservations for customers who contacted the office. The owner needed access to business records, package status, reservation history, activity reports, and training progress. The IT officer needed tools to manage accounts, reset passwords, and block access.

  I implemented these needs as functional and nonfunctional requirements and represented the system's behavior and information through UML diagrams. Considering user needs is important because the system must solve the client's actual business problems and support the people who will use it. If designers misunderstand user needs, the finished system may omit important functions, make everyday tasks harder, or require expensive changes later.  

My Approach to Software Design
  
  My approach to software design begins with understanding the problem and gathering information from the client. I would review interview notes, ask follow-up questions about unclear requirements, identify the system's users, and organize the requirements into functional and nonfunctional categories. I would then use modeling techniques such as use case, activity, sequence, and class diagrams to show system behavior, communication, and data relationships.

  I would also consider security, usability, reliability, and maintenance throughout the design process. For example, the DriverPass design includes individual user accounts, role-based permissions, encrypted connections, account controls, and activity history. I would confirm details that the interview does not specify, such as exact performance targets, supported browser versions, payment-provider arrangements, and the DMV integration method, before implementation rather than making unsupported assumptions. In future projects, I would continue using requirement reviews, UML modeling, stakeholder feedback, and traceability between requirements and design elements. These techniques help make complex systems easier to understand and help ensure that the final design remains connected to the client's needs.
