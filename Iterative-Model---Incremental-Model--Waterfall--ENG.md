# Iterative Model / Incremental Model (inglise keeles)

## Iterative Model
The **Iterative Model** is a software development approach where the development process is divided into cycles (iterations). Each iteration is an additional step in which the software is improved and developed further. Each new iteration builds upon the feedback and test results from previous iterations to enhance the existing system.

![image](https://github.com/user-attachments/assets/306f6ee2-58b1-4ba3-b1cf-0218ca477fab)


* Key Features:
  * **Cyclic nature:** The development process occurs in cycles, where each new iteration is an improvement over the previous ones.
  * **Feedback integration:** At the end of each iteration, feedback is gathered, and changes or additions are made based on that feedback.
  * **Prototyping:** Prototypes are often used to provide early feedback and improve the software.
  * **Flexibility:** The model allows easy changes and responses to changing requirements.
  * **Symbiosis between development and testing:** Each iteration includes both development and testing, making the entire process a continuous quality assurance cycle.

**Iteration Example:** Imagine a software project developing a new web application, such as an online store. In the first iteration, only the basic database and user interface are created. After receiving feedback from users, new features such as payment method integration, product search, and user profile management are added in subsequent iterations. With each iteration, the application is improved based on user needs and feedback.

* **Advantages:**
  * **Flexibility:** Allows quick adaptation to changing demands and market conditions.
  * **Fast development:** Thanks to rapid iteration cycles, working software is delivered early and can quickly reach the market.
  * **Improved quality:** Continuous testing and feedback improve the software quality.
  
* **Disadvantages:**
  * **Time and resource wastage:** If requirements change frequently, each new iteration can be resource-intensive and time-consuming.
  * **Lack of cohesive solutions:** When aiming to create a unified system, an iterative approach might hinder ensuring the overall integrity of the system.

## Incremental Model
**Definition in my own words:** The Incremental Model is a software development approach where the system is built gradually. Each step, or increment, adds new features to the system, but each new part is fully functional and can use previously created components.

* **Key Phases:**
  * **Requirements:** At the beginning of the project, the system’s necessary features are determined.
  * **Design:** A detailed design is created for each increment.
  * **Development:** Each increment is developed separately, starting with smaller features and progressing toward larger components.
  * **Testing:** Each increment is thoroughly tested to ensure the reliability of each system component.
  * **Maintenance:** Once the system is complete, maintenance and improvements are done based on feedback.

**Increment Example:** One incremental development process could be the development of a web application where the first increment builds the user interface and authentication system, the second increment adds product management and shopping cart features, and the third increment develops the payment system. Each part works independently, but together they form a complete application.

* **Advantages of Incremental Development:**
  * **Clear phases:** Each increment is a fully functional part of the system, giving a clear view of the development process.
  * **Cost-effective:** Since each increment is planned and defined precisely, the costs are more predictable.
  * **Focus on quality:** Each increment is fully developed and tested before the next one is added, ensuring the final product is of higher quality from the start.

* **When to use incremental development?**
  * **Clear and fixed requirements:** Suitable for projects where the requirements are well-defined and clear.
  * **Small to medium-sized projects:** Ideal for projects where the final product is built from distinct, separately implemented parts.
  * **Need for fast market entry:** Allows quick market entry as parts of the product are ready independently and can be added quickly.

***

## Waterfall

Waterfall is a well-known branch of the BungeeCord server teleportation package.

![image](https://github.com/user-attachments/assets/7c4b4dfc-05e8-40d2-9adc-af3403ea2309)

### Waterfall focuses on three main areas:
  * **Stability:** Waterfall aims to be stable. This is achieved by making the codebase testable and discouraging practices that lead to proxy lag.
  * **Features:** Waterfall strives to add more features than the canonical BungeeCord.
  * **Scalability:** Waterfall should be capable of handling a large number of concurrent players, considering modern processors, memory, and good network connectivity.

### Waterfall Development Methodology Principles
The Waterfall development methodology is based on eight main principles:
1. All work stages must be documented.
2. The next stage cannot start until the previous one is completed.
3. Skipping stages is excluded.
4. If product requirements change during the development process, the TOR (Terms of Reference) must be revised.
5. No changes can be made to previous stages.
6. Development takes place within a unified product development process, with no iterations.
7. Errors are discovered and fixed only after the development phase in the testing phase.
8. The client can only participate in the product creation during the TOR development phase.

### Advantages of Waterfall Model:
  * **Structured approach:** All stages are predefined and followed according to a fixed plan.
  * **Clear deadlines and stages:** Each stage has clear objectives, which makes progress easily traceable.
  * **Fixed requirements:** Suitable for projects where the requirements do not change.

### Disadvantages of Waterfall Model:
  * **Low flexibility:** If errors are detected later, the whole process might need to be revisited.
  * **Lack of client feedback:** User feedback is included only at the beginning and end of the process, not throughout the development cycle.
  * **Testing in later phases:** Testing happens only after coding, which may cause problems to be fixed late in the process.

**Tools and Alternatives:**
In Waterfall project management, tools like Gantt charts are commonly used to track time and deadlines at each stage. Alternative models like Agile or Spiral offer more flexibility and allow changes throughout the development process.

The Waterfall model is still used in regulated industries (e.g., healthcare, defense) and for complex, well-defined projects.