# Siddarth Kumar

Build, release and infrastructure engineer. I ship mobile apps and run the CI/CD and servers behind them.

DevOps Engineer at [IFT](https://free.technology), working across [Status](https://status.app), [Nimbus](https://nimbus.team) and [Logos](https://logos.co). Before that, Senior React Native Developer at Status.

---

### What I work on

- **Build and release engineering** -> mobile CI/CD for the Status app, built from scratch: signed Android and iOS builds to Google Play, TestFlight and F-Droid, reproducible F-Droid builds, Flatpak packaging
- **Infrastructure** -> production deployments and on-call for Ethereum node fleets with Ansible, Terraform, Consul and Nix
- **Ethereum validators** -> Lido node operator infrastructure at Develp GmbH ([independent on-chain record](https://app.roundbeat.com/operator/1/33/evidence?time=30d))
- **Mobile** -> React Native apps backed by Go and Nim, on the App Store and F-Droid

---

### Projects

| Project | Description | Stars |
|---|---|---|
| [syncup](https://github.com/siddarthkay/syncup) | SyncUp -> open-source Syncthing client for iPhone and Android, with the daemon embedded via gomobile. On the [App Store](https://apps.apple.com/us/app/syncup-client/id6762605078) and [F-Droid](https://f-droid.org/en/packages/com.siddarthkay.syncup/) | ![](https://img.shields.io/github/stars/siddarthkay/syncup?style=flat&logo=github&labelColor=black&color=black) |
| [null-pointer](https://github.com/siddarthkay/null-pointer) | React Native client for devnull, on the [App Store](https://apps.apple.com/us/app/null-pointer/id6825179027) | ![](https://img.shields.io/github/stars/siddarthkay/null-pointer?style=flat&logo=github&labelColor=black&color=black) |
| [react-native-go](https://github.com/siddarthkay/react-native-go) | Starter template bridging a Go backend with a React Native client | ![](https://img.shields.io/github/stars/siddarthkay/react-native-go?style=flat&logo=github&labelColor=black&color=black) |
| [react-native-nim](https://github.com/siddarthkay/react-native-nim) | Starter template connecting a Nim backend with React Native | ![](https://img.shields.io/github/stars/siddarthkay/react-native-nim?style=flat&logo=github&labelColor=black&color=black) |
| [BladeRunner](https://bladerunner.sh) | Ephemeral GitHub Actions runners for iOS and macOS builds, one throwaway macOS VM per job | |
| [AppDrop](https://appdrop.sh) | CLI-first distribution of iOS and Android builds through install links and QR codes | |
| [discord-show-local-time](https://github.com/siddarthkay/discord-show-local-time) | Lightweight Go app that publishes your local time as a Discord Rich Presence status | ![](https://img.shields.io/github/stars/siddarthkay/discord-show-local-time?style=flat&logo=github&labelColor=black&color=black) |

### Work in the open

| Project | What I do there | Stars |
|---|---|---|
| [status-im/status-app](https://github.com/status-im/status-app) | Build and release pipelines for desktop and mobile: Jenkins, Docker, Fastlane, Nix | ![](https://img.shields.io/github/stars/status-im/status-app?style=flat&logo=github&labelColor=black&color=black) |
| [status-im/status-go](https://github.com/status-im/status-go) | CI, toolchain upgrades and cross-platform build fixes | ![](https://img.shields.io/github/stars/status-im/status-go?style=flat&logo=github&labelColor=black&color=black) |
| [status-im/nimbus-eth1](https://github.com/status-im/nimbus-eth1) | Hive integration tests in CI | ![](https://img.shields.io/github/stars/status-im/nimbus-eth1?style=flat&logo=github&labelColor=black&color=black) |
| [status-im/nimbus-eth1-benchmarks](https://github.com/status-im/nimbus-eth1-benchmarks) | Block import benchmarking infrastructure and results | ![](https://img.shields.io/github/stars/status-im/nimbus-eth1-benchmarks?style=flat&logo=github&labelColor=black&color=black) |
| [acid-info/logos-press-engine](https://github.com/acid-info/logos-press-engine) | Fixed a memory leak and an SSRF hole in OG image generation | ![](https://img.shields.io/github/stars/acid-info/logos-press-engine?style=flat&logo=github&labelColor=black&color=black) |

### Upstream contributions

| Project | Contribution | Stars |
|---|---|---|
| [NixOS/nixpkgs](https://github.com/NixOS/nixpkgs) | Added xcbeautify and idb-companion, extended xcodeenv | ![](https://img.shields.io/github/stars/NixOS/nixpkgs?style=flat&logo=github&labelColor=black&color=black) |
| [facebook/react-native](https://github.com/facebook/react-native) | Codegen refactoring -> abstracted parser logic into shared commons | ![](https://img.shields.io/github/stars/facebook/react-native?style=flat&logo=github&labelColor=black&color=black) |
| [ethereum/hive](https://github.com/ethereum/hive) | Fixed hiveproxy Docker image builds | ![](https://img.shields.io/github/stars/ethereum/hive?style=flat&logo=github&labelColor=black&color=black) |
| [OffchainLabs/hashtree](https://github.com/OffchainLabs/hashtree) | Fixed macOS assembler compatibility with LLVM 21+, used in Nimbus | ![](https://img.shields.io/github/stars/OffchainLabs/hashtree?style=flat&logo=github&labelColor=black&color=black) |
| [rjeczalik/notify](https://github.com/rjeczalik/notify) | Fixed a crash on Android x86_64 emulators | ![](https://img.shields.io/github/stars/rjeczalik/notify?style=flat&logo=github&labelColor=black&color=black) |
| [tailwarden/komiser](https://github.com/tailwarden/komiser) | AWS RDS, CloudWatch and IAM resource support | ![](https://img.shields.io/github/stars/tailwarden/komiser?style=flat&logo=github&labelColor=black&color=black) |

---

### Writing

Debugging write-ups with the measurements included, at [siddarthkay.com/blog](https://siddarthkay.com/blog):

- [Building mobile CI/CD for a crypto app from scratch](https://siddarthkay.com/blog/building-mobile-cicd-status-app)
- [A single config line was leaking 1.8GB in our Next.js app](https://siddarthkay.com/blog/og-image-memory-leak-nextjs)
- [Upgrading React Native from 0.63 to 0.73 in a production app](https://siddarthkay.com/blog/react-native-upgrade-status-mobile)
- [A kernel syscall was killing our Android app on x86_64](https://siddarthkay.com/blog/android-seccomp-epoll-crash)
- [Six months of broken iOS builds, fixed by one environment variable](https://siddarthkay.com/blog/ios-build-fails-xcodebuild-not-xcode)

---

### Stack

**Languages**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat&logo=rust&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=c%2B%2B&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-FA7343?style=flat&logo=swift&logoColor=white)
![Nix](https://img.shields.io/badge/Nix-5277C3?style=flat&logo=nixos&logoColor=white)

**Tools & Platforms**

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=node.js&logoColor=white)
![Ethereum](https://img.shields.io/badge/Ethereum-3C3C3D?style=flat&logo=ethereum&logoColor=white)
![NixOS](https://img.shields.io/badge/NixOS-5277C3?style=flat&logo=nixos&logoColor=white)

---

### Stats

![siddarthkay's GitHub stats](https://github-readme-stats.vercel.app/api?username=siddarthkay&show_icons=true&theme=dark&hide_border=true&count_private=true)

---

[![Twitter](https://img.shields.io/badge/@siddarthkay-1DA1F2?style=flat&logo=twitter&logoColor=white)](https://twitter.com/siddarthkay)
[![LinkedIn](https://img.shields.io/badge/siddarth--kumar-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/siddarth-kumar/)
[![Email](https://img.shields.io/badge/siddarthkay@gmail.com-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:siddarthkay@gmail.com)
