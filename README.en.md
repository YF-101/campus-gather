# Campus Gather · 集刻

An MIT-licensed registration and check-in app for campus clubs. Students can sign up and cancel a place. Organizers can publish events, filter the roster, check people in and export the filtered list as CSV. The interface is in Chinese.

[Try the demo](https://our-little-space-d9evhay4626495b-1526450049.tcloudbaseapp.com/campus/demo/) · [中文文档](README.md) · [Report a demo problem](https://github.com/YF-101/campus-gather/issues/new?template=demo-feedback.md)

## Try a check-in

The demo uses fictional attendees and resets on refresh. The CloudBase test domain may show a notice. You can also use the [mobile screenshot](docs/screenshots/showcase-mobile.png) and [roster screenshot](docs/screenshots/showcase-online-roster.png). No sign-in or personal information is needed.

1. Select **许老师** in the identity menu.
2. Choose **我发布的活动** in the hosted demo or **活动管理** in v0.1.0.
3. On **把想法，写成第一个网页**, open **报名与签到**. One of the two attendees has checked in.
4. Next to **林同学**, select **核验到场** and then **确认到场并签到**. Both attendees should now be checked in.

## Run locally

Use Node.js 22.18 or later in the 22.x line and npm. From the repository root, run:

```sh
npm ci
npm run dev
```

Open [the in-memory demo](http://127.0.0.1:3010/demo/). The [local app](http://127.0.0.1:3010/) uses PGlite for persistence. Both work without cloud credentials. Keep the simulated identities on a local machine.

## Verify the behavior

- Run `npm test` to check registration, attendance, roster export and the demo reset.
- Run `npm run test:cloudbase` to check SQL policies in an isolated local database.
- With Docker running and `postgres:16-alpine` available, run `npm run test:postgres` to exercise [concurrent registrations](docs/POSTGRES_CONCURRENCY.md) against PostgreSQL. The local PGlite mode uses an in-process queue.

The hosted demo can be ahead of the default branch. See [the release candidate](https://github.com/YF-101/campus-gather/pull/1) for the scope of cloud verification. A successful demo check-in only verifies the simulated workflow.

For changes, see [CONTRIBUTING.md](CONTRIBUTING.md). Use fictional examples in issues and tests. Keep credentials and attendee information out of public reports. See [SECURITY.md](SECURITY.md) for private reporting guidance.
