---
name: "mac-disk-cleanup"
description: "Free up disk space on my MacBook (mobile dev machine). Use when storage is almost full, or when I ask what to clean, which caches are safe to delete, or how to remove old simulators."
---

# Mac disk cleanup

The machine is an Apple Silicon MacBook Pro used for iOS, Android, React Native/Expo and Flutter development. Most reclaimable space is in developer tooling, not personal files.

## How to work

1. Measure first. Never start with deletions.
2. Rank what was found by size and recommend the biggest wins first.
3. Clear the safe group, then go through the "ask first" group item by item.
4. Measure again and report how much was freed.

If a shell on the Mac itself is available, run the measuring commands directly and get a yes before each group of deletions. Otherwise, give commands to paste into Terminal and ask for the output. A cloud workspace or Linux VM shell is not the Mac: Xcode, Homebrew and simulator commands do not work there.

The Mac uses zsh. Do not put `#` comments inside commands meant for pasting, because interactive zsh does not ignore them by default. Explain in text outside the code block.

If a tool is not installed, skip its command and check for its leftover folders instead (see "Leftovers").

## 1. Measure

```bash
df -h /System/Volumes/Data
du -sh ~/Library/Developer/Xcode/DerivedData ~/Library/Developer/Xcode/Archives ~/Library/Developer/Xcode/*DeviceSupport ~/Library/Developer/CoreSimulator ~/Library/Android/sdk ~/.android/avd ~/.gradle ~/.npm ~/.yarn ~/.cocoapods ~/.pub-cache ~/.ollama ~/.m2 ~/.nvm ~/.rbenv ~/.asdf ~/.cache ~/Library/Caches ~/Library/Application\ Support/MobileSync ~/Downloads ~/.Trash 2>/dev/null | sort -h
xcrun simctl runtime list
```

System Settings > General > Storage gives the overall breakdown. For anything unexplained:

```bash
du -xhd 1 ~ ~/Library 2>/dev/null | sort -h | tail -30
```

## 2. Safe: rebuilt or re-downloaded automatically

Quit Xcode, Android Studio and running builds first. The next builds will be slower.

| What | Command |
|---|---|
| Xcode build data | `rm -rf ~/Library/Developer/Xcode/DerivedData` |
| Device symbols | `rm -rf ~/Library/Developer/Xcode/iOS\ DeviceSupport` |
| Simulators with no runtime | `xcrun simctl delete unavailable` |
| Gradle caches | `rm -rf ~/.gradle/caches ~/.gradle/daemon` |
| npm | `npm cache clean --force` |
| Yarn, if installed | `yarn cache clean` |
| CocoaPods | `pod cache clean --all` |
| Dart/Flutter | `dart pub cache clean` |
| Homebrew | `brew cleanup -s --prune=all` and `brew autoremove` |

For `~/Library/Caches`, list the largest folders and clear those, with the apps closed:

```bash
du -sh ~/Library/Caches/* 2>/dev/null | sort -h | tail -15
```

## 3. Ask first: often the biggest wins

- **Simulator devices:** deleting loses the apps, logins and data inside them. Devices can be recreated in Xcode.
- **Simulator runtimes:** several GB each. List with `xcrun simctl runtime list`, delete with `xcrun simctl runtime delete ID`. Keep the newest iOS runtime, because recent Xcode versions may refuse to build iOS projects without the platform installed. Re-download with `xcodebuild -downloadPlatform iOS`.
- **Xcode Archives:** keep archives of released App Store versions, since their dSYMs are needed to symbolicate crashes.
- **Android:** unused emulators in Device Manager; old system images, NDKs and build-tools in SDK Manager.
- **Gradle distributions:** old versions in `~/.gradle/wrapper/dists`.
- **Ollama models:** `ollama list`, then `ollama rm MODEL`.
- **Project folders:** `npx npkill` lists `node_modules` by size. Also check `Pods` and `build` folders in inactive projects.
- **Old language versions:** `nvm ls`, `rbenv versions`, `asdf list`. Check which versions projects still use.
- **Docker, if installed:** `docker system df`, then `docker system prune -a`. Do not add `--volumes` without a clear yes, because volumes can hold local databases.
- **Downloads:** old `.dmg`, `.zip`, `.ipa`, `.apk` files.
- **iPhone backups:** Finder > device > Manage Backups. Deleted backups cannot be recovered.
- **Trash:** empty it last, after checking its contents.

### Keep only one iOS version

List what exists first with `xcrun simctl list devices` and `xcrun simctl runtime list`. Show which entries would be deleted, get a yes, then delete by ID with `xcrun simctl delete UDID` and `xcrun simctl runtime delete ID`. Watch, TV and Vision simulators count as separate platforms, so ask about them too.

## 4. macOS update files and System Data

- Delete old "Install macOS" apps from `/Applications`.
- Local Time Machine snapshots can inflate System Data. List with `tmutil listlocalsnapshots /`, then thin with `tmutil thinlocalsnapshots / 99999999999 4`. This removes local restore points, so ask first.
- Do not delete anything in `/System`, `/private/var` or `/Library/Updates` by hand. Restarting often clears temporary system files.

## 5. Leftovers from uninstalled tools

Removing a tool usually leaves its caches. Replace TOOL with the name:

```bash
which -a TOOL
find ~ /usr/local /opt/homebrew -maxdepth 4 -iname "*TOOL*" -not -path "*/node_modules/*" 2>/dev/null
```

Yarn example: `~/.yarn`, `~/.config/yarn`, `~/.cache/yarn`, `~/Library/Caches/Yarn`, `~/.cache/node/corepack`, `~/.yarnrc`, `~/.yarnrc.yml`. Leave `yarn.lock` and `.yarn` folders inside project repositories alone.

## Never delete

- `~/.ssh`, `~/.gnupg`, keychains, signing certificates, provisioning profiles
- Android keystores (`.jks`, `.keystore`), including `~/.android/debug.keystore`
- `~/Library/Application Support` as a whole
- Source code, or a repository with uncommitted or unpushed work

## Finish

Run `df -h /System/Volumes/Data` again. Report space before and after, what was removed, and the largest remaining items. Freed space can take a few minutes to appear.