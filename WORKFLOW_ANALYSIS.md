# 📋 Analisis Workflow UML vs Implementasi Code

## 🎯 RFU (Request for Update) Points dari UML

Berdasarkan UML yang diberikan, berikut adalah 6 titik RFU yang harus ada dalam sistem:

### ✅ 1. RFU: BPO tidak di-approve DH dan Div H
**UML Flow:** BPO SH Request → Review & Approve DH Head → Sesuai? (No) → Kembali ke Request Document

**Implementasi saat ini:** ✅ **SUDAH ADA**
- File: `/src/app/components/bpo/DocumentDetail.tsx`
- Department Head & Division Head bisa klik "Request for Update" 
- Field: `bpoHeadApprovalStatus` & `bpoDivApprovalStatus` dengan value "Rejected"
- BPO SH melihat notifikasi RFU di `/src/app/components/bpo/DocumentRequests.tsx`

**Status:** ✅ SESUAI UML

---

### ⚠️ 2. RFU: PI SH ke BPO SH
**UML Flow:** PI SH Assign Document → Sesuai? (No) → Kembali ke Review & Approve DH Head

**Implementasi saat ini:** ✅ **SUDAH ADA (PARTIAL)**
- File: `/src/app/data/mockData.ts` - Field `shpiRfuStatus`, `shpiRfuNotes`, `shpiRfuDate`
- BPO SH bisa melihat RFU dari SH PI di `/src/app/components/bpo/DocumentRequests.tsx`
- BPO SH melihat banner "dokumen dikembalikan (RFU) dari BPM"

**Yang BELUM ada:**
- ❌ SH PI tidak punya UI untuk melakukan RFU ke BPO SH
- ❌ Tidak ada page/modal untuk SH PI melakukan "Reject Assignment" dan kirim RFU

**Rekomendasi:**
- Tambahkan tombol "RFU to BPO" di page SH PI saat mereview ticket "New" sebelum assign ke PI Officer
- Tambahkan form input catatan RFU
- Update status dokumen: `status = "-"`, `ticketStatus = "New"`, `shpiRfuStatus = "RFU"`

---

### ⚠️ 3. RFU: PI Officer ke PI SH
**UML Flow:** PI SH Review Draft Document → Sesuai? (No) → Kembali ke PI Officer Drafting

**Implementasi saat ini:** ❌ **BELUM ADA**

**Apa yang seharusnya ada:**
- SH PI harus bisa RFU draft yang disubmit PI Officer
- Status dokumen: `status = "Drafting"`, increment `rfuCount`
- PI Officer melihat notifikasi RFU dan harus revisi draft

**Rekomendasi:**
```typescript
// Tambahkan field di mockData.ts:
pioffRfuFromSHPI?: boolean;
pioffRfuNotes?: string;
pioffRfuDate?: string;
pioffRfuBy?: string;
```

---

### ⚠️ 4. RFU: PG SH ke PI Officer (Kesesuaian & Major)
**UML Flow:** PG SH Review & Approve Draft → Major/Minor? → Major → Kembali ke PI Officer Drafting

**Implementasi saat ini:** ❌ **BELUM ADA**

**Apa yang seharusnya ada:**
- SH PG harus bisa memilih "Major" atau "Minor" saat review
- Jika MAJOR → dokumen kembali ke PI Officer dengan `status = "Drafting"`
- Jika MINOR → dokumen lanjut ke PG Officer dengan `status = "Finalized"` untuk revisi minor

**Rekomendasi:**
```typescript
// Tambahkan field:
shpgReviewDecision?: "Major" | "Minor" | null;
majorRfuToPIOffNotes?: string;
majorRfuToPIOffDate?: string;
```

**Alur yang benar:**
- Status "Review" → SH PG pilih Major/Minor
- Major → `status = "Drafting"`, assigned ke PI Officer yang sama
- Minor → `status = "Finalized"`, assigned ke PG Officer

---

### ⚠️ 5. RFU: PG SH ke PG Officer (Minor)
**UML Flow:** PG SH Review & Approve Draft → Major/Minor? → Minor → PG Officer Revise Minor

**Implementasi saat ini:** ❌ **BELUM SESUAI UML**

**Implementasi sekarang:**
- SH PG approve → langsung ke "Finalized" → Circulate Approval
- Tidak ada mekanisme "Revise Minor" yang dilakukan PG Officer sebelum circulate

**Yang seharusnya ada (sesuai UML):**
1. SH PG pilih "Minor" → PG Officer harus revisi minor dulu
2. PG Officer selesai revisi minor → Submit ke SH PG untuk approval final
3. SH PG approve final → Baru ke "Finalized" dan mulai Circulate Approval

**Rekomendasi:**
- Tambahkan sub-status untuk Minor Revision
- PG Officer punya tab "Minor Revision" untuk handle ini
- Setelah minor revision done → kembali ke SH PG untuk final approval

---

### ⚠️ 6. RFU: Circulate Approval (Minor & Major)
**UML Flow:** PG Officer Circulate Approval → RFU? (Yes) → Kembali ke Upload document final & waiting approve

**Implementasi saat ini:** ⚠️ **SUDAH ADA tapi TIDAK SEQUENTIAL**

**Implementasi sekarang:**
- File: `/src/app/components/bpm/DocumentCirculation.tsx`
- Approval routing ada field `status: "RFU"`
- Tapi: semua stakeholder approve PARALEL, bukan SEQUENTIAL

**Yang seharusnya (sesuai UML):**
- ✅ Approval SEQUENTIAL (satu per satu)
- ✅ Jika ada RFU dari stakeholder → dokumen kembali ke PG Officer
- ✅ PG Officer revisi → upload lagi → approval restart dari awal

**Status saat ini:**
- ❌ Circulate tidak sequential
- ❌ Tidak ada mekanisme "restart approval" setelah RFU

---

## 📊 Summary Status Implementasi

| No | RFU Point | Status | Priority |
|---|---|---|---|
| 1 | BPO tidak di-approve DH & Div H | ✅ Sudah sesuai | - |
| 2 | PI SH ke BPO SH | ⚠️ Partial (data ada, UI kurang) | 🔴 HIGH |
| 3 | PI Officer ke PI SH | ❌ Belum ada | 🔴 HIGH |
| 4 | PG SH ke PI Officer (Major) | ❌ Belum ada | 🔴 HIGH |
| 5 | PG SH ke PG Officer (Minor) | ❌ Belum sesuai UML | 🟡 MEDIUM |
| 6 | Circulate Approval (Sequential) | ⚠️ Ada tapi tidak sequential | 🔴 HIGH |

---

## 🔧 Rekomendasi Perbaikan

### Priority 1: Sequential Approval (RFU #6)
**File:** `/src/app/components/bpm/DocumentCirculation.tsx`

**Current:** Semua approval paralel
**Should be:** Sequential - approval satu per satu berdasarkan `sequence`

```typescript
// Logic yang harus ditambahkan:
// 1. Hanya tampilkan approval button untuk approver dengan sequence paling kecil yang belum approve
// 2. Setelah approve → unlock approval berikutnya
// 3. Jika ada RFU → reset semua approval, kembali ke status "Pending"
```

### Priority 2: SH PI RFU to BPO (RFU #2)
**File:** `/src/app/components/bpm/DocumentIntake.tsx`

Tambahkan tombol "RFU to BPO" saat SH PI mereview ticket "New":
- Input field untuk catatan RFU
- Update `shpiRfuStatus = "RFU"`
- Kembalikan dokumen dengan `status = "-"`, `ticketStatus = "New"`

### Priority 3: Major/Minor Decision (RFU #4 & #5)
**File:** `/src/app/components/bpm/DocumentReview.tsx` (SH PG review)

Tambahkan decision point:
```typescript
// Saat SH PG approve draft dari PI Officer
- [ ] Major Revision → Kembali ke PI Officer (status = "Drafting")
- [ ] Minor Revision → Ke PG Officer untuk revisi (status = "Finalized" + flag "needsMinorRevision")
- [ ] Approved → Langsung ke Circulate (status = "Finalized")
```

### Priority 4: PI SH to PI Officer RFU (RFU #3)
**File:** Create new workflow in PI SH review

SH PI harus bisa RFU draft PI Officer:
- Tombol "RFU to PI Officer"
- Dokumen kembali ke `status = "Drafting"`
- Increment `rfuCount`

---

## 🎯 Action Items

### Phase 1: Sequential Approval ✅
- [ ] Update `DocumentCirculation.tsx` untuk sequential approval
- [ ] Implementasi RFU dari stakeholder → restart approval
- [ ] Tambahkan indicator "Your turn to approve" hanya untuk current sequence

### Phase 2: Major/Minor Split ✅  
- [ ] Tambahkan decision modal di SH PG review
- [ ] Implementasi "Major" → kembali ke PI Officer
- [ ] Implementasi "Minor" → ke PG Officer untuk minor revision
- [ ] Tambahkan tab "Minor Revision" di PG Officer dashboard

### Phase 3: Complete RFU Flows ✅
- [ ] SH PI RFU to BPO (UI + logic)
- [ ] SH PI RFU to PI Officer (review draft)
- [ ] Semua RFU tracking fields di mockData

### Phase 4: Testing & Validation ✅
- [ ] Test semua 6 RFU scenarios
- [ ] Validate sequential approval flow
- [ ] Ensure status transitions sesuai UML

---

## 📝 Notes

**Perbedaan terbesar antara UML vs Current Code:**
1. **Sequential vs Parallel Approval** - UML jelas menunjukkan sequential, code sekarang parallel
2. **Major/Minor Decision** - UML memiliki decision point yang clear, code belum ada
3. **RFU Tracking** - Data fields sudah ada, tapi workflow UI belum complete

**Kesimpulan:**
Sistem sudah punya foundation yang bagus (data model sudah siap), tapi workflow UI belum fully implement semua decision points dan RFU scenarios dari UML.
