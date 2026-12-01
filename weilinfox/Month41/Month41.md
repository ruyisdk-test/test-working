# Month 41 工作报告 26/11/02-26/11/30

+ 测试 Ruyi 0.54.0 和 0.55.0 测试版本提交测试报告
    + [!104 Add 0.54.0 test report](https://gitee.com/yunxiangluo/ruyisdk-test/pulls/104)
    + [!105 Add 0.55.0 test report](https://gitee.com/yunxiangluo/ruyisdk-test/pulls/105)
+ ruyisdk-website 仓库关闭 1 个 pr
    + [pages(flasher): add WebUSB fastboot flashing with board profiles #596](https://github.com/ruyisdk/ruyisdk-website/pull/596)
+ ruyisdk-website 仓库审核 1 个 pr
    + [update contact email #650](https://github.com/ruyisdk/ruyisdk-website/pull/650)
+ ruyisdk-website 仓库提交 31 个 pr
    + [feat(theme): add dark mode and refresh the light design system site-wide #615](https://github.com/ruyisdk/ruyisdk-website/pull/615)
    + [components(home): unify partner logo responsive sizing #616](https://github.com/ruyisdk/ruyisdk-website/pull/616)
    + [layout: unify page spacing and back-to-top positioning #617](https://github.com/ruyisdk/ruyisdk-website/pull/617)
    + [Update English and German translations #619](https://github.com/ruyisdk/ruyisdk-website/pull/619)
    + [theme: place the color mode switch below back to top #620](https://github.com/ruyisdk/ruyisdk-website/pull/620)
    + [icons: use lucide glyphs in download cards #621](https://github.com/ruyisdk/ruyisdk-website/pull/621)
    + [Little fox for #620 #621 #622](https://github.com/ruyisdk/ruyisdk-website/pull/622)
    + [pages(riscv-specs): align the layout with the shared page design #624](https://github.com/ruyisdk/ruyisdk-website/pull/624)
    + [i18n: detect and remember the preferred language #625](https://github.com/ruyisdk/ruyisdk-website/pull/625)
    + [ci(packages-api): export provisioning plugins during index generation #626](https://github.com/ruyisdk/ruyisdk-website/pull/626)
    + [feat(tryruyi): provision board images over WebUSB fastboot #629](https://github.com/ruyisdk/ruyisdk-website/pull/629)
    + [fix(tryruyi): extract local images in place and stabilize the flashing sidebar #630](https://github.com/ruyisdk/ruyisdk-website/pull/630)
    + [feat(tryruyi): add a localized device flashing guide #631](https://github.com/ruyisdk/ruyisdk-website/pull/631)
    + [feat(tryruyi): add a graphical WebUSB image provisioner #632](https://github.com/ruyisdk/ruyisdk-website/pull/632)
    + [Fix #576 #633](https://github.com/ruyisdk/ruyisdk-website/pull/633)
    + [feat(device): support dd-v1 provisioning #634](https://github.com/ruyisdk/ruyisdk-website/pull/634)
    + [pages(downloads): preserve filenames when decoding fails #635](https://github.com/ruyisdk/ruyisdk-website/pull/635)
    + [fix(device): keep flashing locked until disk write and verification finish #636](https://github.com/ruyisdk/ruyisdk-website/pull/636)
    + [fix(device): prevent reopening an active image directory picker #637](https://github.com/ruyisdk/ruyisdk-website/pull/637)
    + [fix(device): prepare all images before selecting target disks #638](https://github.com/ruyisdk/ruyisdk-website/pull/638)
    + [feat(device): use desktop mirror downloads when available #639](https://github.com/ruyisdk/ruyisdk-website/pull/639)
    + [fix(device): distinguish image download failures from local errors #640](https://github.com/ruyisdk/ruyisdk-website/pull/640)
    + [feat(device): select dd target disks in the sidebar #641](https://github.com/ruyisdk/ruyisdk-website/pull/641)
    + [fix(device): require in-page disk selection for dd provisioning #642](https://github.com/ruyisdk/ruyisdk-website/pull/642)
    + [fix(device): remove the redundant disk selection cancel action #643](https://github.com/ruyisdk/ruyisdk-website/pull/643)
    + [fix(device): preload the provisioning runtime #644](https://github.com/ruyisdk/ruyisdk-website/pull/644)
    + [feat(device): show image extraction progress #645](https://github.com/ruyisdk/ruyisdk-website/pull/645)
    + [Fix #532 #646](https://github.com/ruyisdk/ruyisdk-website/pull/646)
    + [build(device): use ruyi-imager-core submodule #647](https://github.com/ruyisdk/ruyisdk-website/pull/647)
    + [fix(ci): check out the head commit of automated update PRs #648](https://github.com/ruyisdk/ruyisdk-website/pull/648)
    + [pages(device): document browser flashing limits and image updates #649](https://github.com/ruyisdk/ruyisdk-website/pull/649)
+ packages-index 仓库提交 7 个 pr
    + [board-image/openbsd-riscv64-live: remove version 7.6.0 #232](https://github.com/ruyisdk/packages-index/pull/232)
    + [board-image/canmv-\*-k230: fix broken download links #234](https://github.com/ruyisdk/packages-index/pull/234)
    + [board-image/openbsd-riscv64-live: bump to version 8.0 #237](https://github.com/ruyisdk/packages-index/pull/237)
    + [board-image/freebsd-riscv64-mini-live: bump to version 14.5 #238](https://github.com/ruyisdk/packages-index/pull/238)
    + [board-image/buildroot-sdk-sipeed-licheervnano: bump to version 0.20261109.0 #239](https://github.com/ruyisdk/packages-index/pull/239)
    + [board-image/armbian-orangepi-rv2-minimal: bump to version 26.11.0-trunk.120 #241](https://github.com/ruyisdk/packages-index/pull/241)
    + [board-image/armbian-starfive-visionfive2-minimal: bump to version 26.11.0-trunk.120 #242](https://github.com/ruyisdk/packages-index/pull/242)
+ ruyisdk-test/ruyi-pytest 仓库提交 2 个 commit
    + tests: add bin compat test for 0.54.0 [660b968](https://github.com/ruyisdk-test/ruyi-pytest/commit/660b968b6a8e5bbbb99196f8b9bbfda836ebbaff)
    + tests: cover 0.55 config, XDG, SemVer and porcelain download changes [44bfb37](https://github.com/ruyisdk-test/ruyi-pytest/commit/44bfb3797ddb0121ae4978a7380b2e2414a412f0)
+ ruyisdk-test/ruyi-image-mirror 仓库提交 1 个 commit
    + ci: allow forced dated releases and bundle provisioning plugins [704874b](https://github.com/ruyisdk-test/ruyi-image-mirror/commit/704874bcf6ff633d419a55bd661a91cd56c33292)
+ ruyisdk-test/ruyi-imager-webview 仓库提交 2 个 commit
    + [a91c84a...e1224ef](https://github.com/ruyisdk-test/ruyi-imager-webview/compare/a91c84a4f84841de67aa7e62d925f020bbe146ff...e1224efecf2fce04f0411b0b7d3d09ca67100e11) 1,896 additions and 0 deletions
+ ruyisdk-test/ruyi-imager-electron 仓库提交 15 个 commit
    + [b738b96...3385058](https://github.com/ruyisdk-test/ruyi-imager-electron/compare/b738b966840bf9a84017fda14c57fecfd03176f6...3385058d9d420b0d27fc9caa3032e56a34ca370f) 6,347 additions and 0 deletions
