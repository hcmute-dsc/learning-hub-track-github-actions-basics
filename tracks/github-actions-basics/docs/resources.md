## Tài liệu chính thức của GitHub Actions

- [GitHub Actions documentation](https://docs.github.com/en/actions): trang gốc, đọc mục "Get started" nếu muốn ôn lại [chương 1](../modules/01-actions-basics/lessons/01-what-is-actions.md).
- [Understanding GitHub Actions](https://docs.github.com/en/actions/get-started/understand-github-actions): event, workflow, job, step, runner ([chương 1](../modules/01-actions-basics/lessons/01-what-is-actions.md)).
- [Workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax): tra cứu mọi khóa trong file workflow.
- [Events that trigger workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows): mọi event, kể cả `pull_request` và `pull_request_target`.
- [Contexts reference](https://docs.github.com/en/actions/reference/workflows-and-actions/contexts) và [Expressions](https://docs.github.com/en/actions/reference/workflows-and-actions/expressions): `github`, `env`, `vars`, `secrets`, `matrix`, `hashFiles`, `always()`.

## Theo chương

- [Chương 2](../modules/02-deploy-pages/lessons/01-pages-workflow.md): [Using custom workflows with GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages); công cụ kiểm tra link [lychee](https://github.com/lycheeverse/lychee) và [lychee-action](https://github.com/lycheeverse/lychee-action).
- [Chương 3](../modules/03-ci-tests/lessons/01-tests-and-exit-code.md): [Building and testing Node.js](https://docs.github.com/en/actions/tutorials/build-and-test-code/nodejs); [About rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets); [Node.js test runner](https://nodejs.org/api/test.html).
- [Chương 4](../modules/04-variables-secrets/lessons/01-env-and-vars.md): [Variables](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-variables); [Using secrets in GitHub Actions](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets); [Managing environments for deployment](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments).

## Công cụ

- [actionlint](https://github.com/rhysd/actionlint): kiểm tra file workflow trên máy, bắt cả một số lỗi bảo mật.
- [Extension GitHub Actions cho VS Code](https://marketplace.visualstudio.com/items?itemName=GitHub.vscode-github-actions).

## Học tiếp

- [GitHub Actions trung cấp](/tracks/github-actions-intermediate): matrix, cache, artifact, tái sử dụng workflow, bảo mật workflow và một pipeline CI/CD hoàn chỉnh.

## Track liên quan

- [GitHub Actions và Docker: từ portfolio đến pipeline](/tracks/actions-docker): chương 1–2 và phần bảo mật của track này lấy từ đó; track kia đi tiếp sang Docker, Docker Compose và đẩy image lên GHCR.
- [Tự động hoá với Discord](/tracks/discord-webhook-automation): dùng secrets và workflow chạy theo lịch để gửi tin vào Discord.
