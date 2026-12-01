# AWS SAA-C03 Review Notes

These are the review guide I used to review for the AWS Certified Solutions Architect – Associate (SAA-C03) exam. I passed in November 2026.

I wrote them after finishing Adrian Cantril's course. By that point I'd seen every service once. What I still needed was practice matching a scenario to the right service, so that's what these notes focus on.

## What's inside

- The services that show up most on the exam: IAM, S3, EC2, VPC, databases, and decoupling
- Decision tables for things that are easy to mix up (SG vs NACL, Multi-AZ vs read replicas, SQS vs SNS vs Kinesis, and more)
- Exam tips, common traps, and "if you see X, pick Y" question patterns
- A scenario-to-service map and a list of numbers worth memorizing, which I read the night before the exam

## Files

- `aws-saa-c03-review.pdf`: ready to read
- `aws-saa-c03-review.tex`: LaTeX source, if you want to edit it

To build the PDF yourself:

```
pdflatex aws-saa-c03-review.tex
pdflatex aws-saa-c03-review.tex
```

(Run it twice so the table of contents fills in.)

## A heads-up

AWS changes limits and features all the time, so double-check anything important against the official docs. These notes work best as a final review, not as your only study material.

If you spot a mistake, open an issue or a PR. Good luck on your exam!