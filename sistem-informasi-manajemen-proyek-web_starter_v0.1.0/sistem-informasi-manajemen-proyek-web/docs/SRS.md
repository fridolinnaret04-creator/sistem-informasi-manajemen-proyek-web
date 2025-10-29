# SRS – Sistem Informasi Manajemen Proyek Berbasis Web

**Versi Dokumen:** v0.1.0 (Draft)  
**Tanggal:** 29 Oktober 2025 (Asia/Jakarta)  
**Status:** Draft untuk review

---

## 1. Pendahuluan

### 1.1 Tujuan
Dokumen SRS ini mendefinisikan kebutuhan fungsional dan non‑fungsional untuk pengembangan Sistem Informasi Manajemen Proyek berbasis web (selanjutnya disebut **SIMP**). Dokumen digunakan oleh tim produk, pengembang, QA, UX, dan pemangku kepentingan lain sebagai acuan tunggal.

### 1.2 Ruang Lingkup
SIMP menyediakan fitur inti: manajemen proyek, sprint/phase, tugas & sub‑tugas, penugasan, pelacakan progres, kolaborasi (komentar & lampiran), kalender, pelaporan, dan notifikasi. Sistem ditujukan bagi organisasi kecil–menengah hingga enterprise ringan.

### 1.3 Definisi, Akronim, Singkatan
- **PM**: Project Manager  
- **Dev**: Developer  
- **QA**: Quality Assurance  
- **Stakeholder**: Pemangku kepentingan  
- **MVP**: Minimum Viable Product  
- **NFR**: Non‑Functional Requirement  

### 1.4 Referensi
- Konvensi Commit: Conventional Commits (feat/fix/docs/chore).  
- Versioning: Semantic Versioning 2.0.0.  
- Keamanan: OWASP ASVS L2, OWASP Top 10 2021.  
- Kepatuhan privasi: UU PDP No. 27/2022 (ID).  

---

## 2. Gambaran Umum

### 2.1 Persona & Aktor
- **Admin Sistem**: mengelola user, peran, konfigurasi organisasi.
- **Project Manager (PM)**: membuat proyek, sprint, backlog, melacak KPI.
- **Anggota Tim (Dev/QA/Desainer)**: menerima & memperbarui tugas, unggah lampiran.
- **Stakeholder (Viewer)**: melihat progres & laporan read‑only.

### 2.2 Lingkungan Operasional
- **Front‑end**: Web SPA (React/Vue/Next), responsif desktop & mobile.  
- **Back‑end**: RESTful API (Node.js/Express atau Laravel), DB relasional (PostgreSQL/MySQL).  
- **Deploy**: Docker, CI/CD (GitHub Actions), hosting cloud.  

### 2.3 Asumsi & Ketergantungan
- Pengguna memiliki koneksi internet stabil.  
- Sistem autentikasi mendukung OAuth 2.0/SSO opsional.  
- Integrasi email/Notifikasi (SMTP/FCM) tersedia.  

---

## 3. Kebutuhan Bisnis (Business Needs)
1. Meningkatkan visibilitas status proyek lintas tim secara real‑time.
2. Mempercepat perencanaan & eksekusi tugas melalui backlog yang terprioritaskan.
3. Menyediakan pelaporan kemajuan dan beban kerja.
4. Memastikan audit trail perubahan untuk akuntabilitas.

**Sasaran KPI**  
- Lead time tugas menurun ≥20% dalam 3 bulan.  
- Keterlambatan sprint turun ≥25%.  
- Kepuasan stakeholder ≥80% (survey triwulanan).  

---

## 4. Kebutuhan Fungsional (Functional Requirements)

### 4.1 Autentikasi & Otorisasi
FR‑001: Pengguna dapat mendaftar/login menggunakan email & password.  
FR‑002: Admin dapat mengundang pengguna via email.  
FR‑003: Sistem menerapkan RBAC dengan peran: Admin, PM, Member, Viewer.  
FR‑004: Reset password via tautan email.  

### 4.2 Manajemen Organisasi & Proyek
FR‑010: PM/Admin dapat membuat, mengubah, mengarsipkan proyek.  
FR‑011: Proyek memiliki atribut: nama, deskripsi, tanggal mulai/akhir, status, label.  
FR‑012: Setiap proyek memiliki anggota dengan peran spesifik di proyek.  

### 4.3 Backlog, Sprint/Phase & Tugas
FR‑020: PM membuat backlog berisi **issue** tipe: Task, Bug, Story, Epic.  
FR‑021: PM memprioritaskan backlog (MoSCoW / skor).  
FR‑022: PM membuat Sprint/Phase dengan durasi & tujuan.  
FR‑023: Issue memiliki: judul, deskripsi, assignee, reporter, status (To Do, In Progress, In Review, Done), prioritas, story point, label, due date.  
FR‑024: Workflow status dapat dikonfigurasi per proyek (opsional).  
FR‑025: Sub‑task & checklist dalam issue.  
FR‑026: Komentar & mention (@user) dalam issue.  
FR‑027: Lampiran file (pdf, docx, png, jpg, zip) per issue.  
FR‑028: Riwayat perubahan (audit log) per issue.  
FR‑029: Board Kanban/Swimlane untuk drag‑and‑drop status.  

### 4.4 Kalender & Penjadwalan
FR‑040: Tampilan kalender (bulanan/mingguan) untuk due date, sprint cadence.  
FR‑041: Sinkronisasi iCal read‑only untuk viewer (opsional).  

### 4.5 Pelaporan & Dashboard
FR‑050: Dashboard proyek menampilkan burndown/burnup chart sprint.  
FR‑051: Laporan workload per anggota (jam/SP).  
FR‑052: Laporan SLA/Lead Time/Cycle Time.  
FR‑053: Ekspor laporan ke PDF/CSV.  

### 4.6 Notifikasi
FR‑060: Notifikasi in‑app & email untuk kejadian: assignment, komentar, due‑soon, status berubah.  
FR‑061: Preferensi notifikasi per pengguna.  

### 4.7 Pencarian & Filter
FR‑070: Pencarian full‑text issue & proyek.  
FR‑071: Filter multi‑kriteria (status, assignee, label, sprint, tanggal).  

### 4.8 Integrasi (Tahap Lanjutan)
FR‑080: Webhook outbound (issue.created, issue.updated, sprint.closed).  
FR‑081: Integrasi Drive/Cloud Storage untuk lampiran (opsional).  
FR‑082: SSO (Google/Microsoft) opsional.  

### 4.9 Administrasi
FR‑090: Manajemen peran, izin granular, pengaturan organisasi.  
FR‑091: Konfigurasi kategori/label global.  

---

## 5. Kebutuhan Non‑Fungsional (NFR)

### 5.1 Kinerja & Skalabilitas
NFR‑001: p95 waktu respons API < 300 ms untuk endpoint non‑streaming.  
NFR‑002: Mendukung ≥ 500 pengguna aktif bersamaan pada tier standar.  
NFR‑003: Pagination & indeks DB untuk query berat.

### 5.2 Keandalan & Ketersediaan
NFR‑010: Uptime tahunan ≥ 99.5% (MVP), target jangka panjang 99.9%.  
NFR‑011: Backup harian + retensi 30 hari; RPO ≤ 24 jam, RTO ≤ 4 jam.  

### 5.3 Keamanan
NFR‑020: Penyimpanan password dengan Argon2/BCrypt cost memadai.  
NFR‑021: TLS 1.2+ end‑to‑end; HSTS; Secure cookie; CSRF protection.  
NFR‑022: Validasi input & sanitasi (OWASP Top 10).  
NFR‑023: Audit trail pada operasi kritis.  
NFR‑024: Kepatuhan UU PDP (ID) untuk data pribadi.

### 5.4 Kualitas Perangkat Lunak
NFR‑030: Cakupan unit test ≥ 70% modul bisnis inti.  
NFR‑031: Code review wajib via Pull Request.  
NFR‑032: Dokumentasi API otomatis (OpenAPI/Swagger).  

### 5.5 Usability & Aksesibilitas
NFR‑040: Responsif: mobile ≥ 360px; desktop ≥ 1280px.  
NFR‑041: WCAG 2.1 AA untuk kontras & navigasi keyboard.  

### 5.6 Observability
NFR‑050: Logging terstruktur (JSON), tracing (OpenTelemetry), health endpoint `/health` & `/ready`.

---

## 6. Domain Data & Model

### 6.1 Entitas Utama (Ringkas)
- **User**(id, name, email, role, status)
- **Organization**(id, name)
- **Project**(id, org_id, name, desc, start_at, end_at, status)
- **Sprint**(id, project_id, name, goal, start_at, end_at)
- **Issue**(id, project_id, type, title, desc, status, priority, story_point, assignee_id, reporter_id, due_at)
- **Subtask**(id, issue_id, title, done)
- **Comment**(id, issue_id, user_id, content, created_at)
- **Attachment**(id, issue_id, file_url, filename, size)
- **Label**(id, name, color)
- **IssueLabel**(issue_id, label_id)
- **AuditLog**(id, entity, entity_id, action, actor_id, payload, created_at)

### 6.2 Aturan Bisnis Ringkas
- Issue **Done** mensyaratkan seluruh subtask selesai atau dikecualikan oleh PM.  
- Sprint **Close** otomatis menghitung burndown & memindahkan sisa issue ke backlog.  

---

## 7. Antarmuka Pengguna (Wireframe Deskriptif)
- **Dashboard Proyek**: ringkasan KPI, burndown, aktivitas terbaru.  
- **Backlog Board (Kanban)**: kolom status, drag‑and‑drop issue, filter.  
- **Issue Detail**: deskripsi, checklist, komentar, lampiran, log perubahan.  
- **Laporan**: tabel workload, grafik burnup/burndown, ekspor.  
- **Pengaturan**: anggota proyek, peran, label.  

---

## 8. Antarmuka API (Draft OpenAPI ringkas)
```
GET    /api/v1/auth/me
POST   /api/v1/auth/login
POST   /api/v1/auth/register
POST   /api/v1/auth/logout
POST   /api/v1/password/forgot
POST   /api/v1/password/reset

GET    /api/v1/projects
POST   /api/v1/projects
GET    /api/v1/projects/{id}
PATCH  /api/v1/projects/{id}
DELETE /api/v1/projects/{id}

GET    /api/v1/projects/{id}/sprints
POST   /api/v1/projects/{id}/sprints
PATCH  /api/v1/sprints/{id}
POST   /api/v1/sprints/{id}/close

GET    /api/v1/projects/{id}/issues
POST   /api/v1/projects/{id}/issues
GET    /api/v1/issues/{id}
PATCH  /api/v1/issues/{id}
DELETE /api/v1/issues/{id}
POST   /api/v1/issues/{id}/comments
POST   /api/v1/issues/{id}/attachments

GET    /api/v1/reports/burndown?project_id=..&sprint_id=..
GET    /api/v1/reports/workload?project_id=..
```
---

## 9. Kriteria Penerimaan (Acceptance Criteria) — contoh
**FR‑021 Prioritasi Backlog**  
*Given* PM berada di halaman backlog  
*When* PM mengubah prioritas issue  
*Then* urutan backlog diperbarui dan tersimpan; histori perubahan tercatat.  

**FR‑029 Board Kanban**  
*Given* Member menyeret issue dari **In Progress** ke **In Review**  
*When* drop dilepas  
*Then* status issue berubah, notifikasi terkirim ke assignee & reporter.  

---

## 10. Backlog Produk (Prioritas)
### 10.1 MoSCoW Summary
- **Must‑Have (Rilis 1.0 – MVP)**: Auth (FR‑001..004), Proyek (FR‑010..012), Backlog & Issue (FR‑020..029), Notifikasi dasar (FR‑060), Pencarian/Filter (FR‑070..071), Dashboard burndown sederhana (FR‑050), Laporan workload dasar (FR‑051), NFR‑020 (keamanan inti), NFR‑030..032 (kualitas minimal), Observability dasar.
- **Should‑Have (Rilis 1.1)**: Sprint penuh (FR‑022, FR‑029 lengkap), SLA/Lead/Cycle Time (FR‑052), Ekspor PDF/CSV (FR‑053), Preferensi notifikasi (FR‑061).
- **Could‑Have (Rilis 1.2+)**: iCal (FR‑041), Webhook (FR‑080), Integrasi Storage/SSO (FR‑081..082), Workflow kustom (FR‑024).
- **Won’t‑Have (Sekarang)**: Manajemen portofolio lintas proyek kompleks.

### 10.2 Daftar Backlog Terperinci (Top 20)
| ID | Judul | Tipe | Prioritas | Estimasi | Kriteria Selesai (DoD) |
|---|---|---|---|---|---|
| P‑001 | Setup proyek monorepo/CI | chore | Must | 3d | Build, lint, test lulus CI; README awal. |
| A‑001 | Registrasi & Login | feat | Must | 3d | Token aman; validasi; test unit & e2e. |
| A‑002 | RBAC dasar (Admin/PM/Member/Viewer) | feat | Must | 2d | Seeder peran; middleware; test. |
| PRJ‑001 | CRUD Proyek | feat | Must | 3d | Endpoint + UI; validasi; audit log. |
| ISS‑001 | Model Issue + list | feat | Must | 4d | Pagination; filter dasar; test. |
| ISS‑002 | Detail Issue | feat | Must | 3d | View detail; komentar; lampiran. |
| ISS‑003 | Subtask & Checklist | feat | Should | 2d | CRUD subtask; checklist. |
| ISS‑004 | Kanban Board drag‑drop | feat | Must | 4d | DnD; optimistik UI; realtime ringan. |
| SPT‑001 | Sprint CRUD | feat | Should | 3d | Buat, edit, close; hitung metric. |
| RPT‑001 | Burndown dasar | feat | Must | 2d | Grafik harian; data akurat. |
| RPT‑002 | Workload report | feat | Must | 2d | Tabel beban/SP; ekspor CSV. |
| NOT‑001 | Email & in‑app notif | feat | Must | 3d | Templat email; unsubscribe; test. |
| SRCH‑001 | Global search | feat | Must | 2d | Full‑text; highlight hasil. |
| ADM‑001 | Manajemen anggota proyek | feat | Must | 2d | Undang via email; terima/tolak. |
| SEC‑001 | Proteksi CSRF/XSS/Rate limit | sec | Must | 2d | Header keamanan; test keamanan. |
| OBS‑001 | Healthcheck & logging | chore | Must | 1d | `/health`, `/ready`, log JSON. |
| DOC‑001 | OpenAPI/Swagger | docs | Must | 1d | Dok API build otomatis. |
| UI‑001 | Layout responsif | ui | Must | 2d | Breakpoint mobile/desktop; WCAG dasar. |
| DEV‑TOOL | Seed data demo | chore | Should | 1d | Seeder: 1 org, 2 proyek, 10 issue. |
| OPS‑001 | Backup harian | ops | Should | 1d | Job backup + verifikasi restore. |

### 10.3 Roadmap Rilis (Garis Besar)
- **v1.0.0 (MVP, 6–8 minggu)**: Must‑Have seluruhnya.  
- **v1.1.0 (4 minggu)**: Should‑Have utama.  
- **v1.2.0 (rolling)**: Could‑Have & peningkatan.

---

## 11. Definition of Done
- Implementasi memenuhi acceptance criteria & NFR terkait.  
- Unit test + e2e lulus CI; cakupan ≥ target.  
- Review kode oleh minimal 1 orang.  
- Dokumentasi user & API diperbarui.  
- Tidak ada bug blocker/kritis terbuka.  

---

## 12. Risiko & Mitigasi
| Risiko | Dampak | Prob. | Mitigasi |
|---|---|---|---|
| Skop merayap | Keterlambatan | Sedang | MoSCoW, freeze skop tiap sprint. |
| Performa query | UX buruk | Sedang | Indeks DB, caching, profil query. |
| Kebocoran data | Berat | Rendah | Penetration test, enkripsi, least privilege. |

---

## 13. Rencana Uji (Ringkas)
- **Unit Test**: service, repository, util.  
- **Integration Test**: endpoint utama (auth, issue, proyek).  
- **E2E**: alur inti (login → buat proyek → buat issue → geser di board).  
- **Security Test**: authz bypass, injection, SSRF, file upload.  

---

## 14. Artefak GitHub (Siap Commit)
Struktur repo yang disarankan:
```
project-management-system/
├─ README.md
├─ LICENSE
├─ CHANGELOG.md
├─ docs/
│  ├─ SRS.md
│  └─ api/
│     └─ openapi.yaml
├─ backend/
│  ├─ src/
│  ├─ tests/
│  ├─ Dockerfile
│  └─ README.md
├─ frontend/
│  ├─ src/
│  ├─ tests/
│  ├─ Dockerfile
│  └─ README.md
├─ .github/
│  ├─ ISSUE_TEMPLATE/
│  │  ├─ bug_report.md
│  │  └─ feature_request.md
│  └─ workflows/
│     ├─ ci.yml
│     └─ release.yml
└─ infra/
   └─ docker-compose.yml
```

### 14.1 Versi & Rilis
- **Semantic Versioning**: `MAJOR.MINOR.PATCH` (contoh: 1.0.0).  
- **Tag Git**: `v1.0.0` di rilis.  
- **CHANGELOG.md** mengikuti *Keep a Changelog*.

---

## 15. Pelacakan & Versi Dokumen
- **v0.1.0**: Draft awal SRS + backlog prioritas.  
- **v0.2.0**: Tambah detail API & diagram arsitektur.  
- **v1.0.0**: SRS final untuk rilis MVP.  

---

## 16. Lampiran
- Glosarium istilah manajemen proyek dan agile.  
- Contoh definisi metrik (Lead Time, Cycle Time).
