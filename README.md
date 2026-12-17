# ClearPath Benefits

Find the help your family is already eligible for — in 2 minutes, in your language.

ClearPath Benefits checks a household against five major US support programs
(SNAP, Medicaid/CHIP, WIC, LIHEAP, free/reduced school meals) from six plain
questions, shows the math behind every verdict, and produces a document
checklist and next step for each program. English / 中文 toggle. The check
runs entirely on-device; an optional account (Amplify Auth + Postgres) saves
checklists and renewal reminders.

![ClearPath Benefits first screen](docs/first-screen.png)

![Sample results with document checklists](docs/results-demo.png)

## Run locally

```sh
python3 -m http.server 8000 --directory .
# open http://localhost:8000  (append #demo for a sample family, #zh for Chinese)
```

## Deploy (AWS Amplify, free Basic plan)

Built with the AWS Amplify skill from the AWS Agent Toolkit
(`aws agent-toolkit add-skill --skill-name aws-amplify`, AWS CLI ≥ 2.43):

```sh
aws amplifygen3 create --name clearpath-benefits
aws amplifygen3 deploy            # preview URL
aws amplifygen3 deploy --env production
```

## Cost to run

$0/month on the Amplify Basic plan (25 apps, 100 GB transfer, 1M requests;
resources pause at allowance instead of billing). No credit card required
with social sign-up.

## Disclaimer

Independent guide, not a government agency. Thresholds are simplified 2026
federal guidelines; states set many of their own limits. Confirm on the
official program page before applying.

## License

MIT — see [LICENSE](LICENSE).
