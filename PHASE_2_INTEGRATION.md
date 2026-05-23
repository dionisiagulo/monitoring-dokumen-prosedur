# Phase 2 Integration - Quality Management System

## Status: ✅ SELESAI

Phase 2 telah berhasil diimplementasikan dengan mengintegrasikan dua komponen utama ke dalam workflow lifecycle dokumen.

## Komponen yang Diintegrasikan

### 1. UploadDraftWizard (Status: Drafting)
**Lokasi**: `/src/app/components/bpm/UploadDraftWizard.tsx`

**Fitur**:
- Wizard 3 langkah untuk upload draft dokumen
- **Step 1**: Informasi Dokumen (validasi title & description)
- **Step 2**: Upload Draft File (PDF/DOC/DOCX, max 10MB)
- **Step 3**: Review & Konfirmasi sebelum submit

**Integrasi**:
- Muncul di `DocumentManagementNew.tsx` pada **Step 2 (Upload Document)** ketika status = `"Drafting"`
- Menggantikan form upload sederhana yang sebelumnya ada
- Callback `onComplete`: Status otomatis berubah ke `"Review"` setelah submit berhasil
- Callback `onCancel`: Batal upload dan kembali ke dashboard

### 2. SHPGReviewPanel (Status: Review)
**Lokasi**: `/src/app/components/bpm/SHPGReviewPanel.tsx`

**Fitur**:
- Panel review untuk SH-PG (Section Head - Process Governance)
- Menampilkan informasi dokumen lengkap
- Preview & download draft file
- Action buttons:
  - **Approve**: Dokumen lanjut ke status `"Finalized"` untuk stakeholder approval
  - **RFU (Request for Update)**: Dokumen kembali ke status `"Drafting"` untuk revisi PI Officer

**Integrasi**:
- Muncul di `DocumentManagementNew.tsx` pada **Step 1 (Status & PG Flow)** ketika status = `"Review"`
- Menggantikan form review sederhana yang sebelumnya ada
- Callback `onApprove`: Status otomatis berubah ke `"Finalized"`
- Callback `onRFU`: Status kembali ke `"Drafting"`, increment `rfuCount`

## Lifecycle Workflow (Sinkronisasi Lengkap)

```
┌─────────────────┐
│  Development    │  BPO request dokumen baru
│  (FR-01, FR-02) │  ↓ BPO Head Approval (FR-04) ✅ Phase 1
└─────────────────┘
         ↓
┌─────────────────┐
│    Drafting     │  PI Officer upload draft
│    (FR-06)      │  ↓ UploadDraftWizard (3 steps) ✅ Phase 2
└─────────────────┘
         ↓
┌─────────────────┐
│     Review      │  SH-PG review draft
│  (FR-08, FR-12) │  ↓ SHPGReviewPanel (Approve/RFU) ✅ Phase 2
└─────────────────┘
         ↓
    ┌────┴────┐
    │         │
Approve    RFU → Kembali ke Drafting
    │
    ↓
┌─────────────────┐
│   Finalized     │  Stakeholder approval (sequential A→B→C)
│  (FR-14~FR-18)  │  ↓ Semua stakeholder approve
└─────────────────┘
         ↓
┌─────────────────┐
│      Done       │  Dokumen published
│    (FR-22)      │
└─────────────────┘
```

## Perubahan File

### File yang Dimodifikasi:
1. **`/src/app/components/bpm/DocumentManagementNew.tsx`**
   - Ditambahkan import `UploadDraftWizard` dan `SHPGReviewPanel`
   - Step 1 (Status & PG Flow): Integrasi `SHPGReviewPanel` untuk status `"Review"`
   - Step 2 (Upload Document): Integrasi `UploadDraftWizard` untuk status `"Drafting"`
   - Grid layout disesuaikan: full-width untuk wizard, hide right panel saat Drafting

### File Baru (Dibuat Manual oleh User):
1. **`/src/app/components/bpm/UploadDraftWizard.tsx`**
   - Komponen wizard 3-langkah untuk upload draft
   - File validation: format & size
   - Step indicator visual
   - Toast notifications

2. **`/src/app/components/bpm/SHPGReviewPanel.tsx`**
   - Komponen review panel untuk SH-PG
   - Document info display
   - Draft preview & download
   - Approve/RFU actions dengan notes

## Testing Checklist

### ✅ Status: Drafting
- [ ] UploadDraftWizard muncul di Step 2
- [ ] Validasi Step 1: title & description required
- [ ] Validasi Step 2: file upload (format & size)
- [ ] Step 3: review summary sebelum submit
- [ ] Submit berhasil → status berubah ke "Review"

### ✅ Status: Review
- [ ] SHPGReviewPanel muncul di Step 1
- [ ] User dengan role `SH_PG` dapat approve/RFU
- [ ] User non-SH_PG hanya bisa view status
- [ ] Approve → status berubah ke "Finalized"
- [ ] RFU → status kembali ke "Drafting", rfuCount increment

## Role Access Control

### PI Officer (PI-OFF)
- **Development**: Assign dokumen, requirement discussion
- **Drafting**: Upload draft menggunakan UploadDraftWizard ✅
- **Review**: View status review SH-PG
- **Finalized**: View stakeholder approval progress

### SH-PG (Section Head - Process Governance)
- **Review**: Review draft menggunakan SHPGReviewPanel ✅
  - Approve → lanjut ke Finalized
  - RFU → kembali ke Drafting untuk revisi

### BPO Staff/Head
- **Development**: Create request, BPO Head approval ✅ Phase 1
- **Finalized**: Stakeholder approval (jika termasuk dalam routing)

## Phase 3 Preview (Upcoming)

Phase 3 akan fokus pada:
1. **Sequential Stakeholder Approval** (FR-14~FR-18)
   - Level A → Level B → Level C approval flow
   - Approval routing management
   - RFU handling dari stakeholder

2. **Meeting & Communication** (FR-19~FR-21)
   - MoM (Minutes of Meeting) management
   - Auto-trigger meeting berdasarkan RFU
   - Notification system

3. **Final Review & Publication** (FR-22~FR-23)
   - Final review sebelum publish
   - Publication workflow
   - Archive & version control

## Notes

- Semua komponen menggunakan mock data dari `/src/app/data/mockData.ts`
- Reload halaman digunakan untuk refresh data (akan diganti dengan state management di production)
- Toast notifications memberikan feedback user untuk setiap action
- Backward compatibility tetap dijaga untuk role lama (BPM_Officer, BPM_Section, dll)

---

**Last Updated**: Phase 2 Complete - Upload Wizard & SH-PG Review Integrated
**Next**: Phase 3 - Stakeholder Sequential Approval
