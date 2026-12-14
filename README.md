<p align="center">
  <a href="https://github.com/AdityaGhosh2002/lynx-superapp">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
      <img src="assets/banner-light.svg" width="100%" alt="Aditya Ghosh. Senior Software Engineer, web and app infrastructure and tools. Creator of lynx-superapp.">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/aditya-ghosh-6468a4187/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="https://medium.com/@ghoshaditya02"><img src="https://img.shields.io/badge/Medium-000000?style=for-the-badge&logo=medium&logoColor=white" alt="Medium"></a>
  <a href="https://www.npmjs.com/package/lynx-superapp"><img src="https://img.shields.io/badge/npm-CB3837?style=for-the-badge&logo=npm&logoColor=white" alt="npm"></a>
  <a href="https://github.com/AdityaGhosh2002?tab=repositories"><img src="https://img.shields.io/badge/Repositories-24292F?style=for-the-badge&logo=github&logoColor=white" alt="Repositories"></a>
</p>

Hi, I'm Aditya, a Senior Software Engineer at [Nucleus Software](https://www.nucleussoftware.com), working on web and app infrastructure and tools. Outside work I build open source. My main project is [lynx-superapp](https://github.com/AdityaGhosh2002/lynx-superapp), a micro-frontend framework for mobile.

## 📱 lynx-superapp

[![npm version](https://img.shields.io/npm/v/lynx-superapp?style=flat-square)](https://www.npmjs.com/package/lynx-superapp)
[![npm downloads](https://img.shields.io/npm/dm/lynx-superapp?style=flat-square)](https://www.npmjs.com/package/lynx-superapp)
[![licence](https://img.shields.io/npm/l/lynx-superapp?style=flat-square)](https://github.com/AdityaGhosh2002/lynx-superapp/blob/main/LICENSE)

Micro-frontends for mobile, built on [Lynx](https://lynxjs.org). A shell app loads mini-apps at runtime, so each team can build and deploy its own screens without rebuilding the shell.

<p align="center">
  <a href="https://github.com/AdityaGhosh2002/superapp-demo"><img src="https://raw.githubusercontent.com/AdityaGhosh2002/superapp-demo/main/docs/screenshots/01-home.png" width="250" alt="Home screen of the arcade demo, made of widgets from separate mini-apps"></a>
  <a href="https://github.com/AdityaGhosh2002/superapp-demo"><img src="https://raw.githubusercontent.com/AdityaGhosh2002/superapp-demo/main/docs/screenshots/02-arcade-snake.png" width="250" alt="Snake running as a mini-app, with a separate on-screen controller"></a>
  <a href="https://github.com/AdityaGhosh2002/superapp-demo"><img src="https://raw.githubusercontent.com/AdityaGhosh2002/superapp-demo/main/docs/screenshots/06-leaderboard.png" width="250" alt="Leaderboard reading scores from the shared SQL database"></a>
</p>

- **Isolated mini-apps:** they never import each other, and reach the shell only through a host object limited by declared permissions.
- **Shared data:** events, shared state, and one SQLite database with live queries. A bridge connects existing Redux or Zustand stores.
- **Offline support:** the app starts from a saved registry list and opens mini-apps from bundles kept on the device.
- **Safer releases:** signed registries, bundle integrity checks, version fallbacks and crash-loop protection.

```sh
npm install lynx-superapp
```

[Framework](https://github.com/AdityaGhosh2002/lynx-superapp) · [Small examples](https://github.com/AdityaGhosh2002/superapp-examples) · [Arcade demo with an Android app](https://github.com/AdityaGhosh2002/superapp-demo)

## ✍️ Writing

I write about super apps and shipping mobile UI at runtime on [Medium](https://medium.com/@ghoshaditya02).

**lynx-superapp: the framework**

1. [Super apps on Lynx: introducing lynx-superapp](https://medium.com/@ghoshaditya02/super-apps-on-lynx-introducing-lynx-superapp-94ccebf4553c)
2. [Mini-apps that never import each other](https://medium.com/@ghoshaditya02/mini-apps-that-never-import-each-other-066ab05340c4)
3. [A shared SQLite database inside your mobile app](https://medium.com/@ghoshaditya02/a-shared-sqlite-database-inside-your-mobile-app-21fc23d790c1)
4. [Offline-first super apps](https://medium.com/@ghoshaditya02/offline-first-super-apps-74fe9aa3e65b)

**Runtime UI delivery**

1. [The layout-API trap](https://medium.com/@ghoshaditya02/the-layout-api-trap-d2ee85ef1239)

## 🛠️ Tech stack

**Languages**

<p>
  <a href="https://www.typescriptlang.org"><img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"></a>
  <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript"><img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"></a>
  <a href="https://dev.java"><img src="https://img.shields.io/badge/Java-B45309?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java"></a>
  <a href="https://kotlinlang.org"><img src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin"></a>
  <a href="https://www.python.org"><img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"></a>
  <a href="https://go.dev"><img src="https://img.shields.io/badge/Go-007D9C?style=for-the-badge&logo=go&logoColor=white" alt="Go"></a>
  <a href="https://en.cppreference.com/w/c"><img src="https://img.shields.io/badge/C-5C6BC0?style=for-the-badge&logo=c&logoColor=white" alt="C"></a>
  <a href="https://isocpp.org"><img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++"></a>
  <a href="https://dart.dev"><img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart"></a>
</p>

**Mobile and web**

<p>
  <a href="https://lynxjs.org"><img src="https://img.shields.io/badge/Lynx-111827?style=for-the-badge" alt="Lynx"></a>
  <a href="https://react.dev"><img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React"></a>
  <a href="https://flutter.dev"><img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter"></a>
  <a href="https://developer.android.com"><img src="https://img.shields.io/badge/Android-2E7D32?style=for-the-badge&logo=android&logoColor=white" alt="Android"></a>
  <a href="https://redux.js.org"><img src="https://img.shields.io/badge/Redux-764ABC?style=for-the-badge&logo=redux&logoColor=white" alt="Redux"></a>
  <a href="https://zustand.docs.pmnd.rs"><img src="https://img.shields.io/badge/Zustand-443E38?style=for-the-badge" alt="Zustand"></a>
</p>

**Backend and data**

<p>
  <a href="https://nodejs.org"><img src="https://img.shields.io/badge/Node.js-2E7D32?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js"></a>
  <a href="https://modernjs.dev"><img src="https://img.shields.io/badge/Modern.js-1F2937?style=for-the-badge" alt="Modern.js"></a>
  <a href="https://gin-gonic.com"><img src="https://img.shields.io/badge/Gin-0077A8?style=for-the-badge&logo=gin&logoColor=white" alt="Gin"></a>
  <a href="https://flask.palletsprojects.com"><img src="https://img.shields.io/badge/Flask-374151?style=for-the-badge&logo=flask&logoColor=white" alt="Flask"></a>
  <a href="https://grpc.io"><img src="https://img.shields.io/badge/gRPC-244C5A?style=for-the-badge" alt="gRPC"></a>
  <a href="https://www.sqlite.org"><img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite"></a>
</p>

**Build tools**

<p>
  <a href="https://lynxjs.org/rspeedy/"><img src="https://img.shields.io/badge/Rspeedy-111827?style=for-the-badge" alt="Rspeedy"></a>
  <a href="https://gradle.org"><img src="https://img.shields.io/badge/Gradle-02303A?style=for-the-badge&logo=gradle&logoColor=white" alt="Gradle"></a>
  <a href="https://maven.apache.org"><img src="https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white" alt="Maven"></a>
  <a href="https://cmake.org"><img src="https://img.shields.io/badge/CMake-064F8C?style=for-the-badge&logo=cmake&logoColor=white" alt="CMake"></a>
</p>

## 🚀 Other projects

| Project | What it is | Built with |
|---|---|---|
| [mapReduceKmeansGRPC](https://github.com/AdityaGhosh2002/mapReduceKmeansGRPC) | Distributed K-means on MapReduce, with failure recovery and a web visualiser | Python, gRPC |
| [myShell](https://github.com/AdityaGhosh2002/myShell) | A Unix shell with redirection, background jobs, history and 26+ built-in commands | C, CMake |
| [gradleJPM](https://github.com/AdityaGhosh2002/gradleJPM) / [mavenJPM](https://github.com/AdityaGhosh2002/mavenJPM) | An npm-style package manager for Java, with lockfiles and version clash detection | Python, Java |
| [excelGolangEngine](https://github.com/AdityaGhosh2002/excelGolangEngine) | An API that builds and edits Excel files from JSON rules | Go, Gin |
| [Inpainting_FMM_FDI](https://github.com/AdityaGhosh2002/Inpainting_FMM_FDI) | Image restoration using two inpainting algorithms | C++ |

I also contribute to other projects. Currently in review: [Wi-Fi-only sync for Saber](https://github.com/saber-notes/saber/pull/1917), an open-source handwriting app.
