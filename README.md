# Hi, I'm Roshan Jhawar

**B.Tech CSE student at VIT Chennai (2024–2028) building backend, cloud and AI systems.**
I like projects that have real failure modes: queues that retry, infrastructure that is defined in code, and models that run on a plain CPU.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Roshan%20Jhawar-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/roshanjhawar)
[![Email](https://img.shields.io/badge/Email-roshanjhawar23%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:roshanjhawar23@gmail.com)

---

## Featured projects

### [QueuePilot](https://github.com/roshanjhawar23/QueuePilot): serverless file processing with failure recovery
Upload a CSV, text or JSON file; a Lambda worker processes it in the background and shows every attempt. Failures are retried with backoff, exhausted jobs land in a real SQS dead-letter queue, and you can retry with corrected parameters or redrive in bulk.
`TypeScript` · `AWS Lambda` · `SQS` · `DynamoDB` · `S3` · `API Gateway` · `AWS SAM` · `React` · `Vitest`
- Idempotent job submission, 5 MB upload limit enforced by S3 itself, errors classified so bad data fails fast and transient errors retry.
- CloudWatch logs, custom metrics, a dashboard and 4 alarms; includes unit tests and a live end-to-end suite.

### [CloudModX](https://github.com/roshanjhawar23/CloudModX): internal developer platform on AWS
Register, version, deploy, roll back and audit software modules from one dashboard.
`Python` · `FastAPI` · `PostgreSQL` · `React` · `Docker Compose` · `Terraform` · `AWS (VPC, EC2, RDS, S3, IAM, CloudWatch)` · `GitHub Actions`
- Six-entity relational schema, full audit trail, rollback to the last good version.
- Infrastructure provisioned with Terraform: VPC with public and private subnets, encrypted S3, RDS in private subnets, SSM access with no SSH.
- CI pipeline, tests, issue and PR templates.

### [SmartScreen Privacy System](https://github.com/roshanjhawar23/SmartScreen-Privacy-System): local-first screen privacy for Windows
Recognises the owner by face and blurs or locks the screen when they walk away or a stranger looks on.
`Electron` · `React` · `Node.js` · `Python` · `OpenCV (YuNet, SFace)`
- Runs fully offline on CPU; the Electron UI and the Python vision service talk over IPC.
- Fail-closed design (camera loss or backend crash hides the screen), DPAPI-encrypted face templates, CI and a Python test suite.

### [Project_CONTEXT](https://github.com/roshanjhawar23/Project_CONTEXT): operational context engine for industrial safety
Correlates sensor, permit, maintenance and shift data in a graph model so an incident can be explained, not just flagged.
`Python` · `FastAPI` · `PostgreSQL` · `Neo4j` · `Docker` · `React + TypeScript`

---

## Tech I work with

| | |
|---|---|
| **Languages** | Python, TypeScript / JavaScript, C++, SQL |
| **Backend** | FastAPI, Node.js, REST APIs, SQLAlchemy, PostgreSQL, Neo4j, DynamoDB |
| **Cloud & DevOps** | AWS (Lambda, SQS, S3, VPC, EC2, RDS, CloudWatch), Terraform, AWS SAM, Docker, GitHub Actions, Linux |
| **Frontend / Desktop** | React, Electron |
| **Vision** | OpenCV (face detection and recognition) |

## Currently

- Deepening system design, data structures and algorithms.
- Looking for **software engineering / backend / cloud internships (summer 2027)**.

## Get in touch

The fastest way is [LinkedIn](https://www.linkedin.com/in/roshanjhawar) or [email](mailto:roshanjhawar23@gmail.com).
