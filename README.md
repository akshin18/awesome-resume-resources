# Resume resources for software developers

Start with a job description and a copy of your CV. Pick the three requirements that matter most. For each one, find a project where you can explain what you changed and how you knew it worked.

[Template](#template) · [Examples](#examples) · [ATS checklist](#ats-checklist) · [Prompts](#prompts) · [Tools](#tools)

## Match a job to your experience

Imagine a backend opening that asks for PostgreSQL, reliable background jobs and Kubernetes. Here is how one applicant might sort the evidence.

| Requirement | Evidence from the applicant | What goes on the CV |
| --- | --- | --- |
| PostgreSQL performance | Compared query plans before and after indexing a slow endpoint | Lead with the change and measured latency |
| Reliable background jobs | Added retry tests for duplicate payment events | Describe the failure case the tests cover |
| Kubernetes operations | Deployed through a pipeline owned by another team | Describe the deployment work accurately. Leave cluster administration out |

## Template

Copy this into a document, replace the brackets and delete any section that adds no relevant evidence.

~~~text
[Full name] — [Target role]
[City, country] | [Email] | [GitHub or portfolio URL]

SUMMARY
[Role] with experience in [domain]. Built [system] for [users or use case].

EXPERIENCE
[Role] | [Company] | [Month Year – Month Year]
- [Changed what] using [method], resulting in [verified outcome].
- [Investigated problem] and [implemented fix]. Verified with [test or metric].

PROJECTS
[Project name] | [Public link]
- Built [feature] for [user]. Chose [approach] because [constraint].

SKILLS
Languages: [languages you can discuss in an interview]
Databases and tools: [relevant technologies you used]

EDUCATION
[Degree or training] | [Institution] | [Year]
~~~

## Examples

These are fictional. Use figures only when you can explain the measurement.

**Backend**

- Before — Optimized database queries.
- After — Added a composite PostgreSQL index on account and creation date. In a repeatable load test, p95 latency for order history fell from 820 ms to 240 ms.

**Frontend**

- Before — Improved accessibility.
- After — Fixed keyboard navigation in the checkout dialog so shoppers could select a delivery option, close the dialog and return to the triggering button.

**First developer role**

- Before — Built a task manager in Python.
- After — Built a FastAPI task tracker and wrote integration tests to verify that each user could edit only their own tasks.

## ATS checklist

- [ ] Follow the employer’s requested file format.
- [ ] Use familiar headings such as Experience, Skills and Education.
- [ ] Keep essential details in the main text. Use a single column for predictable reading order.
- [ ] Copy the exported document into a plain-text editor. Check that names, dates and job titles stay together.
- [ ] Use terminology from the job description where it accurately describes your work.
- [ ] Check the fields after uploading. A plain-text check cannot predict how every applicant tracking system will parse a file.

## Prompts

Remove personal contact details, client names and confidential information before sharing a CV with a tool.

**Find evidence gaps**

> Compare the job description below with my CV. For each required skill, quote the exact supporting line from my CV or mark it “missing”. Separate required and preferred skills. Ask me three questions about the most important gaps before suggesting edits.

**Rewrite one bullet**

> Rewrite this bullet in two versions under 35 words each. Emphasize the technical decision in one and the user outcome in the other. Preserve my level of ownership. Use only facts I supplied. If a number is missing, ask how I verified the result.

## Tools

- [GitHub profile README guide](https://docs.github.com/en/account-and-profile/how-tos/profile-customization/managing-your-profile-readme) — give reviewers a starting point for your public projects.
- [AdaptMyCV](https://adaptmycv.app/) — I built this tool to help tailor a CV to a specific job description. Review each suggested edit against your original experience before applying.
