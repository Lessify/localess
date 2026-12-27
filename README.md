> [!IMPORTANT]
> **This repository has moved.** The Localess source code now lives at **[localess/localess](https://github.com/localess/localess)**.
>
> Localess has also moved away from Firebase to a **containerized** deployment. This repository contains the legacy Firebase-based version only.
> This repository is no longer actively developed — please open issues, pull requests, and discussions in the new repository, and update your clones and forks:
>
> ```bash
> git remote set-url origin https://github.com/localess/localess.git
> ```

<br/>
<br/>
<img src="https://github.com/localess/localess/wiki/img/logo-adaptive.svg" alt="logo">
<br/>
<br/>

----

![GitHub](https://img.shields.io/github/license/localess/localess?style=for-the-badge)
![GitHub Sponsors](https://img.shields.io/github/sponsors/Lessify?style=for-the-badge)
![GitHub Repo stars](https://img.shields.io/github/stars/localess/localess?style=for-the-badge)

[![Twitter URL](https://img.shields.io/twitter/url?label=Share%20on%20Twitter&style=for-the-badge&url=https%3A%2F%2Fgithub.com%2Flocaless%2Flocaless)](https://twitter.com/intent/tweet?text=Easy%20way%20to%20manage%20your%20app%20localisation&url=https://github.com/localess/localess&hashtags=i18n,internationalization,localization)
![Twitter Follow](https://img.shields.io/twitter/follow/Lessifyio?style=for-the-badge)

**Localess** is a powerful translation management tool and content management system built using **Angular** and **Firebase**.
With **Localess**, you can easily manage and translate your website or app content into multiple languages, and it uses Artificial Intelligence to translate faster.
The user-friendly interface makes it easy to navigate and the Firebase integration ensures that your translations are stored securely and can be easily accessed from anywhere.
Whether you're a developer looking to expand your app's reach or a business owner looking to expand your online presence in new markets,
**Localess** is the perfect solution for your localization needs.

**Facts**

- It is **Free** forever, you or your company doesn't need to pay.
- It is **Open Source** Software, you also can contribute with code and feedback.
- You pay only for infrastructure where you deploy the **Localess**.

## Translations
![Localess Translation](https://github.com/localess/localess/wiki/img/translation-animation.webp)

## Content
![Localess Content](https://github.com/localess/localess/wiki/img/content-animation.webp)

## Supporting Localess & Lessify Project

**Lessify** is an innovative software company focused on open-source technology and simplifying software for users.
With a commitment to transparency and collaboration, Lessify is dedicated to creating user-friendly software accessible to everyone.

**Localess** is part of the **Lessify Project**, is an open source project with its ongoing development made possible entirely by the support of Sponsors.

Our mission is to create software that's accessible, reliable, and easy to use.
By being sponsored on GitHub, we can focus on improving our projects and building a stronger community.
With your support, we can cover expenses such as hosting, development costs, and more while providing exclusive updates, features, and benefits.

Thank you for considering sponsoring us on GitHub!

## Key Features

- Translation Management Tool :
  - Edit your localisation content in real time.
  - Translate with help of Artificial Intelligence (Google Translate).
  - No application build required anymore.
- Content Management System :
  - Define shape of your content data with Schematics.
  - Define Validation for quality data.
  - Create hierarchical content.
- Low code platform.
- Publish your changes with instant application.
- Google CDN Integration (very fast response time, about 20ms for 5000 translations).
- Easy way to migrate or back data with Import / Export feature.
- User Management with granular permissions.
- Integration via API with any kind of application and language.

## Documentation

1. [Overview](https://github.com/localess/localess/wiki)
2. [Setup](https://github.com/localess/localess/wiki/Setup)
3. [Integration](https://github.com/localess/localess/wiki/Integration)

## Moving to a self-hosted install

A self-hosted Localess install imports spaces from this environment, one space at a time:

1. Deploy this version (functions and hosting) so `/api/migration/**` exists.
2. In Admin → Settings → Migration, generate a migration token and copy it (it is shown once).
3. In the self-hosted install, Admin → Spaces → Import from Firebase: enter this environment's URL and the token,
   pick a space, import. Repeat per space.
4. Revoke the token when the move is done.

The migration API is read-only and answers `404` while no token is configured.

## How it works

**Localess** is using Firebase products to run the application.

```mermaid
flowchart LR
  subgraph Google Cloud Platform
    direction LR
    cdn["Content Delivery Network (CDN) <br/> Cache Requests"]
    subgraph Firebase
      direction LR
      auth["Authentication"]
      storage["Storage"]
      firestore["Firestore"]
      functions["Functions"]
      host["Host"]
    end
    cdn -->|API| Firebase
  end
  subgraph Global Internet
    adminUI["Localess Admin UI<br/>(Browser)"]
    mobileApp["Mobile App<br/>(iOS, Android)"]
    webApp["Web App<br/>(Browser)"]
    serverApp["Server App<br/>(NodeJS, Java/Kotlin, <br/>Python, Rust, Go)"]
  end
  adminUI -->|Manage Data| Firebase
  mobileApp -->|Access Data via API| cdn
  webApp -->|Access Data via API| cdn
  serverApp -->|Access Data via API| cdn
```

Lessify UI is design to manage data in firestore, authentication and storage via Firebase SDK.
Generated data used by exposed API's is store in Storage to make it even faster to access and GCP CDN will cache it for even faster response.

[//]: # 'netstat -aon | findstr 4000'
[//]: # 'taskkill /PID <PID> /F'
[//]: # 'docker build --tag=buildme .'
[//]: # 'git commit --amend --reset-author'
[//]: # 'git rebase -i main~4 main'
[//]: # 'git push origin +main'
[//]: # 'git rebase -i develop~4 develop'
[//]: # 'git push origin +develop'
