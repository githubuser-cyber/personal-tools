# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

**Confirmed (repository + this restyle brief):** the person who owns this toolbox, working in Chinese, using their own phone and computer.

**Inferred (delegated run; interview skipped because the coordinator relayed an already-approved restyle and asked the worker to finish it):** primary use is short, repeated sessions — fill this week's report, stitch screenshots, or move text/images/files between the same person's devices. The job is to finish the small task and leave, not to browse a product.

**Open:** whether anyone besides the owner regularly uses the published GitHub Pages site.

## Product Purpose

个人工具箱 is a set of offline, single-page tools in one browser window: 周报填写, 图片拼接, and 共享剪贴板. Success is that each tool still does its current job after a visual change, with the same Chinese copy and the same static HTML files that open in a browser.

## Positioning

**Confirmed from README and page behavior:**

- The home shell keeps opened tools alive in iframes and switches among them without unloading.
- 周报填写 and 图片拼接 process on-device and do not upload.
- 共享剪贴板 joins devices by a room code, keeps ciphertext on a public relay, and stores history on each device.
- Tools can hand images to each other inside the shell (stitch → clipboard, clipboard → stitch).

A neighboring "toolbox" could list tools; it could not truthfully claim this shell, these three workflows, and this room-based transfer without copying the product.

## Operating Context

- Local open: `python -m http.server 8080`, or double-click `index.html` for basic use. Offline cache, install-as-app, and cross-tool image handoff need http(s).
- Deployed as a static GitHub Pages site.
- Can be installed as a PWA. Weekly report and stitch keep working offline after first open; clipboard needs the network to send and receive.
- Direct URLs: `/`, `/#weekly`, `/#stitch`, `/#clipboard`, plus each tool's own `tools/*/index.html`.
- UI language is Chinese.

## Capabilities and Constraints

**Confirmed capabilities (do not change in this restyle):**

- Home shell: tab switch, last-tab restore, install prompt, clipboard status chip, unread notice, background clipboard reconnect.
- 周报填写: live grouping and sort, paste-to-split, archives, backup import/export, copy report, import draft.
- 图片拼接: vertical / horizontal / grid stitch, long-screenshot dedupe, annotate / mosaic / crop, PNG or JPG export, lightbox.
- 共享剪贴板: join / leave room, random room code, copy join link, send text, paste, pick or drop images and files, history, copy, delete, clear local history, retry, receive large files, image lightbox.

**Confirmed constraints for the current restyle (user-approved):**

- Visual only: layout, typography, color, spacing, contrast, and control sizing may change.
- Clipboard rooms, paste rules, transfer, stitching, and every other tool's logic stay as they are.
- Do not add earlier critique behavior changes (delete confirm, paste confirm).
- UI text stays Chinese. Pages stay static HTML.

**Open:** no accessibility standard is recorded in the repository.

## Brand Commitments

- Product name: 个人工具箱. Short name: 工具箱.
- Tool names: 周报填写, 图片拼接, 共享剪贴板.
- Existing icons live in `icons/`.
- Voice in the current UI is plain and operational.
- Standing visual preference (user choice, 2026-12-21): 常见工具箱 — the usual light toolbox with white cards, blue buttons, and a glass header.

## Evidence on Hand

- `README.md`
- `index.html`, `tools/weekly-report/index.html`, `tools/image-stitch/index.html`, `tools/clipboard/index.html`
- `manifest.webmanifest`, `sw.js`, `assets/pwa.js`, `icons/`
- No testimonials, usage metrics, or brand photography.

## Product Principles

1. The tool stays usable for its current job; a restyle does not invent new steps.
2. One window, three tools, local-first except the clipboard relay.
3. Chinese operational copy stays as written unless a later brief changes it.
4. Static files that open in a browser remain the delivery form.
5. Phone and desktop are both real scenes for these tools.

## Accessibility & Inclusion

No formal standard is recorded. Current pages already use Chinese labels, some `aria-label`s, and keyboard paths on join and send. Contrast and touch-target size may be improved as visual work; behavior and copy stay.
