---
title: "Event 1"
date: 2026-06-13
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---


# Summary Report: First Cloud AI Journey Workshop

### Event Information

- **Event:** Workshop
- **Date & Time:** 09:00, June 13, 2026
- **Location:** 26th Floor, Bitexco Tower, 02 Hai Trieu Street, Saigon Ward, Ho Chi Minh City
- **Role:** Attendee
- **Program:** Workforce Bootcamp – First Cloud AI Journey
- **Internship Company:** Amazon Web Services Viet Nam Company Limited

### Event Objectives

- Share practical knowledge about AWS Cloud, data analytics, DevOps, and modern technology careers
- Provide career orientation and real-world experience for students and young professionals
- Improve technical skills, communication skills, critical thinking, and system-thinking capabilities
- Build and strengthen the First Cloud Journey community
- Connect students and working professionals with mentors, experts, and career opportunities in the technology industry
- Encourage participants to apply cloud computing and artificial intelligence to academic and personal projects

### Speakers

- **Danh Hoang Hieu Nghi** – Former First Cloud Journey member, currently working at Renova Cloud, an AWS Partner
- **Dinh Trung Kien** – Software Engineer at a startup company
- **Nguyen Minh Tho** – First-year student at HUFLIT
- **Dat Pham** – Data Analyst with experience at Camerio and ACB
- **Trong H. Truong** – Experienced DevOps Engineer and internship mentor

### Key Highlights

#### Inspiration, Career Development, and the First Cloud Journey Community

The first session was delivered by **Danh Hoang Hieu Nghi**, a former First Cloud Journey member who is currently working at Renova Cloud.

The session focused on the value of the First Cloud Journey program, the importance of the AWS community, and how students can take advantage of technical projects and networking opportunities.

Key points included:

- The First Cloud Journey program has helped develop multiple generations of technology professionals.
- Former participants have become mentors, managers, team leaders, and industry specialists.
- A successful technology professional should balance:
  - **50% technical skills**
  - **50% customer-facing and communication skills**
- Students should adopt an **“AWS First” mindset** by integrating cloud computing or artificial intelligence into university subjects such as:
  - Web development
  - Database systems
  - Software engineering
  - Artificial intelligence
- Small projects can create meaningful value if they solve real pain points, even when they only have a few users.
- Personal projects can become important evidence of practical experience when included in a CV.

The speaker shared a personal story about accepting an artificial intelligence project for a city while having only basic Python knowledge. Although the project experienced difficulties during the demonstration, the experience eventually became an important career opportunity.

#### Benefits of Participating in the AWS Community

The session also introduced several benefits that students may receive through active participation in the AWS community:

- Opportunities to receive AWS credits ranging from approximately USD 500 to USD 700
- Full certification exam vouchers in selected programs
- Access to mentors and experienced AWS professionals
- Opportunities to join the AWS Community Builder program
- Exposure to international technology communities
- Professional networking through LinkedIn and community events

#### Building a Scalable URL Shortener on AWS

The second technical session was presented by **Dinh Trung Kien** and **Nguyen Minh Tho**.

The session demonstrated how to design and build a scalable URL shortener application using AWS services.

The speakers first identified several limitations of a basic URL shortener architecture:

- Limited scalability
- Weak security
- Slow read and write performance
- High dependency between system components
- Poor performance during sudden traffic increases

The proposed AWS architecture included:

- **Amazon CloudFront** for global content delivery
- **AWS WAF** for web application protection
- **AWS Amplify** for frontend deployment
- **Amazon ECS** for running the Key Generation Service
- **Amazon ElastiCache for Redis** for caching generated keys and frequently accessed links
- **Amazon DynamoDB** as the primary database for storing shortened URL mappings

#### Key Generation and Performance Optimization

A dedicated Key Generation Service was used to generate random shortened keys before users submitted requests.

These keys were stored in Redis so that the application could retrieve them immediately when needed.

This approach provided several benefits:

- Reduced response time
- Improved application performance
- Lower processing load during traffic spikes
- Better scalability
- More stable user experience

#### Decoupling and Defense in Depth

The speakers emphasized the importance of separating system components.

With a decoupled architecture:

- A failure in one service does not immediately affect the entire system.
- Components can be scaled independently.
- Maintenance and troubleshooting become easier.
- Development teams can update services separately.

The architecture also applied a **Defense-in-Depth** security model.

AWS WAF was placed close to the user-facing layer to block malicious requests before they reached the internal application services.

#### Caching Strategy

The session highlighted the importance of always using caching for frequently accessed information.

Instead of continuously querying the database, the most popular shortened links could be stored in Redis.

This helps:

- Reduce database load
- Increase response speed
- Improve system availability
- Handle a larger number of users

#### Live Technical Demonstration

The speakers created a live demonstration and displayed a QR code on the presentation screen.

Participants could scan the QR code with their phones and immediately test the URL shortener application.

This demonstrated that even a seemingly simple application can require a carefully designed architecture to achieve:

- High performance
- Strong security
- Scalability
- Reliability
- Good user experience

#### Data Analytics, Critical Thinking, and Business Strategy

The third session was presented by **Dat Pham**, a Data Analyst with experience at Camerio and ACB.

The session focused on the importance of soft skills and business thinking in the data analytics profession.

A Data Analyst should not only write SQL queries and retrieve numbers. The analyst must also understand:

- The business context
- The needs of report readers
- The reasons behind abnormal values
- The operational impact of the data
- The actions that stakeholders should take

#### Real-World Data Analytics Case Study

The speaker shared a case study from Camerio.

The data showed that beer and alcohol products had high sales volumes but low profit margins.

Instead of simply reporting the numbers, the analyst worked with the Supply Chain and Marketing departments to recommend a different strategy.

The company focused more on core products such as vegetables and meat for large restaurant chains during holiday periods.

This approach helped improve profitability and demonstrated that a skilled Data Analyst should act as a strategic advisor rather than only a report creator.

#### Building Effective Dashboards

The speaker emphasized that dashboards should not only display a list of isolated KPIs.

An effective dashboard should tell a clear business story:

- Is the company’s overall performance stable?
- Which KPI is changing?
- When did the change occur?
- What caused the change?
- Which department is affected?
- What action should be taken?

Dashboard design should guide the reader from an overall business view to detailed root-cause analysis.

#### Five Levels of Professional Development

The session introduced five capability levels:

1. **Learner** – A person who is learning basic skills
2. **Follower** – A person who can complete tasks by following instructions
3. **Problem Solver** – A person who can identify and solve problems
4. **System Thinker** – A person who understands relationships across the entire system
5. **Superstar** – A person who helps shape the organization’s value and direction

The speaker recommended evaluating personal development based on capability levels rather than job titles alone.

#### System Thinking and Market Awareness

A strong Data Analyst should be able to:

- Identify abnormal trends
- Investigate root causes
- Understand multiple departments
- Predict future market changes
- Propose solutions before problems become serious
- Support Sales, Marketing, Supply Chain, Operations, and IT teams

Examples discussed included:

- Preparing pricing strategies before changes in VAT regulations
- Using social media data to identify information about provincial mergers
- Adjusting transportation plans based on market and policy changes

#### The Reality of DevOps Engineering

The fourth session was delivered by **Trong H. Truong**, an experienced DevOps Engineer and mentor.

The session presented a realistic view of the daily responsibilities of a DevOps Engineer.

The speaker clarified that DevOps should not be chosen only because of salary expectations or industry trends.

The actual responsibilities depend heavily on the organization’s size and structure.

A DevOps Engineer may be responsible for:

- Infrastructure configuration
- Networking
- CI/CD pipelines
- Cloud services
- Security
- Monitoring
- Incident response
- Cost management
- Automation
- Technical documentation

In some companies, a DevOps Engineer may manage the entire infrastructure. In larger organizations, the engineer may specialize in only one area, such as maintaining CI/CD pipelines for thousands of repositories.

#### Daily DevOps Responsibilities

The daily work of a DevOps Engineer may include:

- Participating in 24/7 on-call rotations
- Handling incidents
- Debugging system and configuration errors
- Writing runbooks
- Monitoring infrastructure
- Managing cloud costs
- Automating repetitive tasks
- Communicating with development teams
- Identifying the root cause of system failures

The speaker emphasized that a good DevOps Engineer does not need to personally fix every problem.

Instead, the engineer should correctly identify the root cause and assign the issue to the appropriate team.

#### Focus on Fundamentals

Tools and platforms change frequently, but fundamental knowledge remains important.

Participants were advised to develop strong knowledge in:

- Linux operating systems
- Computer networking
- Git
- Software Development Life Cycle
- Cloud computing fundamentals
- Security fundamentals
- Scripting and programming

Linux was highlighted as especially important because it is widely used in large-scale systems.

#### Programming Skills for DevOps

Although DevOps includes operational responsibilities, engineers still need programming knowledge.

Useful languages include:

- Python
- Go
- Shell scripting

Programming skills help DevOps Engineers:

- Automate repetitive work
- Build internal tools
- Debug applications
- Understand system behavior
- Identify whether an issue belongs to the development or operations team

#### Recommended DevOps Learning Path

The speaker recommended starting with a small project such as a URL shortener.

A practical learning path could include:

1. Run the application on a local computer
2. Connect the application to a database
3. Store persistent data
4. Purchase and configure a VPS
5. Deploy the application to the Internet
6. Configure a domain name
7. Enable HTTPS
8. Package the application using Docker
9. Deploy the application to AWS
10. Add monitoring, security, and automation

Participants were advised not to start with an overly complex cloud architecture before understanding the basic components.

### Key Takeaways

#### Career and Community Development

- Technical knowledge alone is not enough; communication and customer-facing skills are equally important.
- Building small practical projects is one of the best ways to improve skills.
- Networking with speakers, mentors, and participants can create future career opportunities.
- LinkedIn is an effective tool for maintaining professional relationships.
- University lecturers can become mentors and provide opportunities for students with strong motivation.
- Personal growth often occurs when individuals step outside their comfort zones.

#### Cloud Architecture

- A simple business problem may require a complex architecture at scale.
- Decoupling improves reliability, scalability, and maintainability.
- Defense in Depth should be applied by placing security controls at multiple layers.
- Caching significantly improves application performance.
- Resources should be prepared in advance when low latency is required.
- DynamoDB is suitable for workloads that require predictable and fast access.
- CloudFront and AWS WAF help improve both performance and security.

#### Data Analytics

- Data Analysts must provide context, not only numbers.
- Critical thinking is required to investigate abnormal results.
- Dashboards should tell a business story.
- Data analysis should support strategic decision-making.
- System thinking helps analysts understand long-term business impact.
- Professional capability is more important than job title.

#### DevOps Engineering

- DevOps work includes operations, automation, monitoring, incident response, security, and cost management.
- Engineers should focus on fundamentals rather than constantly chasing new tools.
- Linux, networking, Git, and SDLC are essential foundations.
- DevOps Engineers should know how to write scripts and understand application code.
- Root-cause analysis is more valuable than attempting to solve every issue independently.
- Repetitive work should be automated.
- Incident solutions should be documented in runbooks.
- Clear communication is essential when working across teams.

### Applying to Work

- Build small AWS projects that solve real-world problems.
- Apply AWS services to university subjects and personal projects.
- Use Amazon CloudFront, AWS WAF, Amazon ECS, Redis, and DynamoDB when designing scalable web applications.
- Apply decoupling and caching to improve application performance.
- Use data analysis to provide strategic recommendations instead of only reporting KPIs.
- Design dashboards that move from general performance to root-cause details.
- Strengthen Linux, networking, Git, and programming knowledge before learning advanced DevOps tools.
- Practice deploying applications from local environments to VPS, Docker, and AWS.
- Automate repetitive infrastructure and operational tasks.
- Create technical documentation and runbooks for common incidents.
- Use AI tools to improve productivity while still understanding the generated code and system behavior.

### Event Experience

Attending the workshop was highly valuable because it combined career inspiration, cloud architecture, data analytics, and DevOps knowledge in a single event.

#### Learning from Experienced Speakers

- The speakers shared real career experiences rather than only theoretical knowledge.
- Their stories helped participants understand both opportunities and challenges in the technology industry.
- The sessions provided practical advice for students beginning their careers.

#### Hands-On Technical Exposure

- The URL shortener session included a live application demonstration.
- Participants used a QR code to directly test the application.
- The technical architecture showed how AWS services can be combined to build scalable and secure systems.
- The demonstration helped explain why performance, caching, decoupling, and security are important.

#### Business and Data Thinking

- The Data Analytics session demonstrated that technical results must be connected to business objectives.
- Real-world case studies showed how data can influence pricing, product strategy, logistics, and profitability.
- The session improved understanding of critical thinking and system thinking.

#### Realistic DevOps Perspective

- The DevOps session provided an honest description of daily responsibilities.
- The speaker explained on-call work, incident handling, debugging, cloud cost management, and documentation.
- The session helped participants avoid unrealistic expectations about the profession.
- The humorous and interactive presentation made a complex topic easier to understand.

#### Networking and Community

- The event provided opportunities to connect with speakers, mentors, students, and technology professionals.
- Participants were encouraged to exchange LinkedIn information.
- The event strengthened the First Cloud Journey community and encouraged participants to bring cloud clubs to universities.

#### Lessons Learned

- Start with small but practical projects.
- Do not wait until you know everything before accepting a challenge.
- Combine technical skills with communication skills.
- Use cloud and AI as tools to solve real problems.
- Always investigate the reason behind technical and business decisions.
- Use artificial intelligence as a productivity tool, but do not depend on it without understanding the output.
- Document knowledge so that other team members can reuse it.
- Step outside the comfort zone to create opportunities for personal and professional growth.

#### Some Event Photos

*Add your event photos here.*

> Overall, the workshop provided a balanced combination of technical knowledge, career orientation, business thinking, and practical experience. It helped me better understand AWS architecture, data-driven decision-making, DevOps responsibilities, and the importance of communication, networking, continuous learning, and community participation.
