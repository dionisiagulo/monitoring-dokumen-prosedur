# Phase 2 Test Scenarios - Upload Wizard & SH-PG Review

## Test Scenario 1: Upload Draft Wizard (Drafting Status)

### Prerequisites
- User login sebagai PI Officer (PI-OFF)
- Document dengan status `"Drafting"`
- BPO Head sudah approve request (FR-04 ✅)

### Test Steps

#### Step 1 - Document Information
1. Buka Document Monitoring di BPM Dashboard
2. Pilih document dengan status "Drafting"
3. Klik "Manage" untuk membuka DocumentManagement
4. Navigasi ke tab "Approval Path"
5. Klik wizard Step 2 (Upload Document)
6. **Expected**: UploadDraftWizard muncul dengan Step 1 aktif

#### Wizard Step 1 Test
- [ ] Document Number ditampilkan (auto-generated, disabled)
- [ ] Document Type ditampilkan (disabled)
- [ ] Title field dapat diedit
- [ ] Description field dapat diedit
- [ ] Version ditampilkan (auto-generated, disabled)
- [ ] Requested By ditampilkan (disabled)
- [ ] Info box berwarna biru muncul dengan peringatan
- [ ] Klik "Lanjutkan" tanpa isi Title → Error toast muncul
- [ ] Isi Title & Description → Klik "Lanjutkan" → Pindah ke Step 2

#### Wizard Step 2 Test
- [ ] Upload area muncul dengan border dashed biru
- [ ] Info "Format: PDF, DOC, DOCX (Max 10MB)" ditampilkan
- [ ] Upload file dengan format .txt → Error toast "Format tidak valid"
- [ ] Upload file > 10MB → Error toast "Ukuran terlalu besar"
- [ ] Upload file valid (.pdf) → Success toast & file info muncul
- [ ] File name & size ditampilkan dengan ikon hijau
- [ ] Textarea "Catatan Tambahan" dapat diisi
- [ ] Warning box berwarna orange muncul dengan info proses selanjutnya
- [ ] Klik "Lanjutkan" tanpa upload file → Error toast
- [ ] Upload file → Klik "Lanjutkan" → Pindah ke Step 3

#### Wizard Step 3 Test
- [ ] Ringkasan semua data ditampilkan di card
- [ ] Document Number, Type, Title, Description, Version, Requested By muncul
- [ ] Draft file name & size ditampilkan
- [ ] Catatan tambahan ditampilkan (jika diisi)
- [ ] Info box hijau muncul: "Proses Selanjutnya" → Review (SH-PG)
- [ ] Klik "Submit Draft" → Loading spinner muncul
- [ ] Success toast: "Draft berhasil disubmit! Status akan berubah ke Review"
- [ ] Setelah 1.5 detik → Page reload
- [ ] **Expected**: Document status berubah ke "Review"

### Validation Points
✅ Step indicator (1-2-3) berubah warna sesuai progress  
✅ "Kembali" button berfungsi untuk kembali ke step sebelumnya  
✅ "Batal" button di Step 1 keluar dari wizard  
✅ File validation: format & size check  
✅ Required field validation di setiap step  
✅ Toast notification untuk setiap action  

---

## Test Scenario 2: SH-PG Review Panel (Review Status)

### Prerequisites
- User login sebagai SH-PG (Section Head - Process Governance)
- Document dengan status `"Review"`
- Draft dokumen sudah di-upload oleh PI Officer

### Test Steps

#### Access Review Panel
1. Buka Document Monitoring di BPM Dashboard
2. Filter status: "Review"
3. Pilih document dengan status "Review"
4. Klik "Manage" untuk membuka DocumentManagement
5. Navigasi ke tab "Approval Path"
6. Di wizard Step 1 (Status & PG Flow)
7. **Expected**: SHPGReviewPanel muncul di right panel

#### Review Panel Display
- [ ] Card header: "SH-PG Review (Process Governance)" dengan gradient orange
- [ ] Status badge: "Menunggu Review SH-PG" (kuning) atau status lainnya
- [ ] Section "Informasi Dokumen" menampilkan:
  - Document Number
  - Tipe Dokumen
  - Judul
  - Versi
  - Status (badge orange)
- [ ] Section "Draft Dokumen" dengan file info:
  - Filename format: `{documentNumber}_Draft_v{version}.pdf`
  - Uploaded by: PI Officer name
  - Button "Preview" & "Download" tersedia

#### RFU History Display (Jika ada)
- [ ] Jika `rfuCount > 0`, red alert box muncul
- [ ] Info "Dokumen ini sudah RFU {count}x"
- [ ] Last RFU date & by who ditampilkan
- [ ] Last RFU notes ditampilkan dalam italic

#### SH-PG Action Test (Pending Status)
**For user with role = "SH_PG":**
- [ ] Section "Review Dokumen" muncul
- [ ] Textarea "Catatan Review" dengan placeholder yang jelas
- [ ] Button "Approve" (hijau) tersedia
- [ ] Button "Request for Update (RFU)" (merah outline) tersedia
- [ ] Klik "Approve" tanpa isi catatan → Error toast
- [ ] Isi catatan → Klik "Approve":
  - [ ] Loading spinner muncul
  - [ ] Success toast: "Dokumen berhasil di-approve!"
  - [ ] Info toast: "Status akan berubah ke Finalized"
  - [ ] Page reload setelah 1.5 detik
  - [ ] **Expected**: Status berubah ke "Finalized"

#### RFU Flow Test
- [ ] Klik button "Request for Update (RFU)"
- [ ] Form RFU muncul dengan:
  - [ ] Red alert box dengan warning
  - [ ] Textarea "Catatan RFU" (required)
  - [ ] Button "Batal" & "Konfirmasi RFU"
- [ ] Klik "Konfirmasi RFU" tanpa isi catatan → Error toast
- [ ] Isi catatan RFU detail → Klik "Konfirmasi RFU":
  - [ ] Loading spinner muncul
  - [ ] Warning toast: "RFU berhasil dikirim! Dokumen dikembalikan ke PI Officer"
  - [ ] Info toast: "Status kembali ke Drafting"
  - [ ] Page reload setelah 1.5 detik
  - [ ] **Expected**: Status berubah ke "Drafting"
  - [ ] **Expected**: `rfuCount` increment (+1)

#### Non-SH-PG User Test
**For user with role != "SH_PG":**
- [ ] Section "Review Dokumen" tidak muncul
- [ ] Orange info box muncul:
  - [ ] Text: "Dokumen sedang menunggu review dari SH-PG"
  - [ ] Info: "Anda akan menerima notifikasi setelah review selesai"
- [ ] Tidak ada action button (read-only mode)

#### Review History Display (Approved/RFU Status)
- [ ] Section "Hasil Review" muncul untuk status non-Pending
- [ ] Card dengan background sesuai status:
  - [ ] Hijau untuk Approved
  - [ ] Merah untuk RFU
- [ ] Icon CheckCircle (Approved) atau XCircle (RFU)
- [ ] Status text: "Approved" atau "Request for Update"
- [ ] Reviewer name & date ditampilkan
- [ ] Review notes ditampilkan dalam box dengan background sesuai

### Validation Points
✅ Role-based access control (SH-PG vs non-SH-PG)  
✅ Required field validation untuk notes  
✅ Status transition: Review → Finalized (Approve)  
✅ Status transition: Review → Drafting (RFU)  
✅ RFU counter increment  
✅ Toast notification untuk setiap action  
✅ Visual feedback: loading spinner, color coding  

---

## Test Scenario 3: Integration Flow (End-to-End)

### Full Lifecycle Test
1. **Development** (Phase 1 ✅)
   - BPO Staff create request
   - BPO Head approve → Status: "Drafting"

2. **Drafting** (Phase 2 ✅)
   - PI Officer upload draft using UploadDraftWizard
   - 3-step wizard completed
   - Submit → Status: "Review"

3. **Review** (Phase 2 ✅)
   - SH-PG review using SHPGReviewPanel
   - **Scenario A - Approve**:
     - SH-PG approve
     - Status → "Finalized"
     - Ready for stakeholder approval
   - **Scenario B - RFU**:
     - SH-PG RFU with notes
     - Status → "Drafting"
     - `rfuCount` increment
     - PI Officer receive notification
     - Loop back to step 2

4. **RFU Loop Test**
   - Document di-RFU 2x
   - **Expected**: `rfuCount = 2`
   - **Expected**: RFU history displayed in SHPGReviewPanel
   - PI Officer revise & re-upload
   - SH-PG review again → Approve
   - Status → "Finalized"

### Cross-Component Test
- [ ] UploadDraftWizard onComplete callback trigger status change
- [ ] SHPGReviewPanel onApprove callback trigger status change
- [ ] SHPGReviewPanel onRFU callback trigger status change & counter update
- [ ] Document list refresh after status change
- [ ] Filter "Review" di DocumentMonitoring menampilkan docs yang benar
- [ ] Wizard step navigation tetap berfungsi setelah reload

---

## Test Scenario 4: Edge Cases & Error Handling

### Edge Case 1: Invalid File Upload
- [ ] Upload file .exe → Rejected
- [ ] Upload file 15MB → Rejected
- [ ] Upload file 0 bytes → Rejected
- [ ] Upload file dengan special characters di nama → Accepted & sanitized

### Edge Case 2: Concurrent Access
- [ ] User A & B buka document yang sama
- [ ] User A approve document
- [ ] User B try to approve → Status sudah berubah
- [ ] **Expected**: Info message "Document status has changed"

### Edge Case 3: Session Timeout
- [ ] User mulai wizard Step 1
- [ ] Wait 30 minutes (simulated)
- [ ] Continue to Step 2
- [ ] **Expected**: Session warning atau auto-save data

### Edge Case 4: Network Error
- [ ] Submit wizard dengan network offline
- [ ] **Expected**: Error toast "Network error, please try again"
- [ ] Data tetap tersimpan di form (tidak hilang)

---

## Performance Test

### Load Test
- [ ] Open 10 documents dengan status berbeda simultaneously
- [ ] **Expected**: No lag, smooth rendering
- [ ] Memory usage < 200MB

### Large File Upload
- [ ] Upload file 9.5MB (near limit)
- [ ] **Expected**: Progress indicator muncul
- [ ] Upload selesai < 5 seconds

---

## Browser Compatibility

Test di browser:
- [ ] Chrome (latest)
- [ ] Firefox (latest)
- [ ] Safari (latest)
- [ ] Edge (latest)

---

## Accessibility Test

- [ ] Tab navigation berfungsi di wizard
- [ ] Screen reader dapat baca semua label
- [ ] Color contrast ratio memenuhi WCAG 2.1 AA
- [ ] Keyboard shortcuts: Esc untuk close dialog

---

## Final Checklist

### Phase 2 Completion Criteria
- [x] UploadDraftWizard terintegrasi di DocumentManagementNew
- [x] SHPGReviewPanel terintegrasi di DocumentManagementNew
- [x] Lifecycle workflow: Drafting → Review → Finalized/RFU
- [x] Role-based access control implemented
- [x] Toast notifications untuk user feedback
- [x] File validation (format & size)
- [x] Required field validation
- [x] RFU counter & history tracking
- [x] Documentation complete (PHASE_2_INTEGRATION.md)
- [ ] All test scenarios passed
- [ ] No critical bugs
- [ ] Performance acceptable
- [ ] Browser compatibility confirmed

### Ready for Phase 3?
Jika semua checklist ✅, maka Phase 2 complete dan ready untuk Phase 3:
- Sequential Stakeholder Approval (Level A → B → C)
- Meeting & Communication Management
- Final Review & Publication Workflow
