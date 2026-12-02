# Conteúdo modularizado

version: 2.1

jobs:
  api-tests:
    docker:
      - image: cimg/node:22.0
    steps:
      - checkout
      - run:
          name: Install Newman
          command: npm install -g newman newman-reporter-htmlextra
      - run:
          name: Run API Tests
          command: |
            mkdir -p results
            newman run ./collections/my-api.json \
              -e ./environments/staging.json \
              -r cli,junit,htmlextra \
              --reporter-junit-export results/junit.xml \
              --reporter-htmlextra-export results/report.html
      - store_test_results:
          path: results
      - store_artifacts:
          path: results/report.html

workflows:
  test:
    jobs:
      - api-tests
```

---

## Best Practices

### Secrets — never hardcode credentials
Always inject sensitive values as CI environment variables/secrets:
- GitHub: `Settings > Secrets and Variables > Actions`
- GitLab: `Settings > CI/CD > Variables`
- Jenkins: `Manage Jenkins > Credentials`
- Azure DevOps: `Pipelines > Variables`

Materialize a protected temporary Newman environment file using a trusted secret provider, then pass only its path with `-e`. Do not put actual secret values in --env-var process arguments. The examples assume that protected file has been prepared; remove it after the job and redact reports.

### Store collection and environment files in the repo
```
/
├── collections/
│   └── my-api.json
├── environments/
│   ├── staging.json
│   └── prod.json
└── results/         ← gitignored, created by Newman
```

Add `results/` to `.gitignore`.

### Always use `if: always()` / `when: always`
Ensure test result artifacts are published even when Newman exits with a failure code.

### Exit codes
Newman exits with code `1` if any tests fail — this automatically fails the pipeline step. Use `--bail` if you want to stop on the first failure rather than running all tests.

---

## How to Generate Configs

1. Confirm the CI platform and tailor the exact syntax
2. Use the correct secret/variable injection syntax for that platform
3. Include artifact publishing steps so test results appear in the CI UI
4. Add comments explaining secrets that need to be configured
5. Keep environment files in the repo (without secrets); inject sensitive values via CI vars

---

## After Completing the Newman CICD output

Once the Newman CICD output is delivered, ask the user:

"Would you like me to generate Postman Test Cases for these commands? (yes/no)"

If the user says **yes**:
- Check if the postman-testcase-generator skill is available in the installed skills list
- If the skill **is available**:
  - Read and follow the instructions in the postman-testcase-generator skill
  - Use the CICD command output above as the input
- If the skill **is NOT available**:
  - Inform the user: "It looks like the postman-testcase-generator skill isn't installed.
    You can install it and re-run.

If the user says **no**:
- End the task here

---

## Limitations

- Use this skill only when the task clearly matches its upstream source and local project context.
- Verify commands, generated code, dependencies, credentials, and external service behavior before applying changes.
- Do not treat examples as a substitute for environment-specific tests, security review, or user approval for destructive or costly actions.
