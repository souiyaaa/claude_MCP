---
description: Full QA testing flow dari Jira ticket ID — fetch, test, report, comment
argument-hint: [TICKET-ID, misal PLATREV-1234]
---

Jalankan full QA testing untuk ticket: **$ARGUMENTS**

Ikuti SEMUA rules di @rules/requirement-testing-v3.md — rules tersebut adalah sumber kebenaran. Jika instruksi di bawah bertentangan dengan rules, ikuti rules.

Flow:
1. Fetch ticket Jira `$ARGUMENTS` (gunakan filter field minimal sesuai AI Rules) → extract Success Path (SP) dan Alternate Path (AP). AC hanya referensi konteks — JANGAN dijadikan testcase.
2. Auto-detect environment dari tabel keyword di rules. Jika ambiguous → tanya user dulu.
3. SUSUN execution plan sebelum testing: group by login state (no-login → user A → user B) dan by halaman. Tampilkan plan singkat, lalu langsung eksekusi.
4. Test semua SP & AP sesuai plan. Ikuti Playwright Efficiency Rules + Token Optimization (snapshot budget, batch evaluate, no screenshot).
5. Kumpulkan semua hasil di memory → tulis report Confluence 1x di akhir pakai `templates/report-template.html`, publish sebagai child dari page 3953065991 (space RT).
6. Comment di Jira ticket pakai `templates/comment-template.html`.
7. Close browser.
