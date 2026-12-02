# Development TODO

- [ ] Define the first feature for the expected plugin workspace
  `plugins/sts-school-manager-3.5.1/` (currently absent locally).
- [x] Define the first theme feature: responsive logo sizing and missing-asset
  fallbacks in `themes/sts-kollegal/` (2026-12-02).
- [ ] Before merging PHP changes, run the PHP syntax check using
  `C:\xampp\php\php.exe -l` on the changed files.
- [ ] For review, audit security, context-appropriate escaping, and separation
  of concerns; lint each modified PHP file.

## STS School Manager open roadmap

**Historical and unverified:** this roadmap was documented as synced from the
configured `plugins/sts-school-manager-3.5.1/Todo.md` (`v3.6.0`), but that
directory is absent locally. The installed plugin copy and its tracker are at
`plugins/sts-school-manager/`; parity and current implementation status were
not audited in this theme task. Branch names, progress notes, and statements
about reviewer or provider testing remain historical claims only. Completed/
released checklist items were intentionally omitted in that historical
documentation.

- [ ] **WhatsApp and SMS result dispatching**
  - [ ] Integrate Twilio or Meta WhatsApp Cloud API for alerts to
    `parent_name` / `whatsapp_no`.
  - [ ] Use pre-approved templates for academic-term results.
  - **Historical progress note (not locally verifiable):** Documentation
    states that implementation is on plugin branch
    `feature/v3.6.0-result-dispatch`. Follow-up fixes for recipient consent,
    approved-template-only WhatsApp delivery, provider-destination matching,
    secret handling, and model/view separation are implemented. Final
    reviewer verification passed. Live provider delivery has not been
    attempted and remains outstanding.
- [ ] **Bulk student photo ZIP uploader**
  - [ ] Accept a ZIP of `{roll_no}.jpg` photos and attach them to student records.
- [ ] **Bilingual report cards (Tibetan and English)**
  - [ ] Embed licensed Qomolangma/Monlam Tibetan fonts in Dompdf.
  - [ ] Add an English-only versus bilingual layout toggle.
- [ ] **CBSE term-weightage customizer**
  - [ ] Configure component weightages and apply up to 5 grace marks per
    subject for borderline passes.
- [ ] **Database health and backup utility**
  - [ ] Export STS schema/data as SQL or JSON.
  - [ ] Schedule weekly cleanup of unlinked or draft records.
- [ ] **Automated test suite**
  - [ ] Add PHPUnit coverage for CBSE grades A1 through E.
  - [ ] Add integration tests for teacher status transitions and permissions.
