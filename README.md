# App Privacy Policies

A central repository for hosting and maintaining privacy policies for my mobile applications.

## Applications

| Application | Privacy Policy |
|---|---|
| Logic Loop | [View Privacy Policy](https://kjagdeesh.github.io/privacy-policies/LogicLoop/) |

## Purpose

This repository provides publicly accessible privacy policies covering data collection, application permissions, advertising, third-party services, and user privacy.

## Hosting

Privacy policies are hosted using GitHub Pages. The deployment workflow publishes the repository root whenever a change is pushed to `main`.

Before the first deployment, open the repository's **Settings** > **Pages** and set the publishing source to **GitHub Actions**.

## Adding an application

Create a folder for each app and place its public policy in `index.html`, together with any assets it needs. For example:

```text
AnotherApp/
  index.html
  app-logo.png
  app-banner.png
```

No workflow change is needed. The new policy will be available at:

```text
https://kjagdeesh.github.io/privacy-policies/AnotherApp/
```

## Updates

Privacy policies will be updated whenever application features or data privacy practices change.
