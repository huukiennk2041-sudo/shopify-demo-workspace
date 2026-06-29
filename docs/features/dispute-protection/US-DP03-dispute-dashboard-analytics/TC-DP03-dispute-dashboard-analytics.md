test_cases:
  - id: TC-DP03-dispute-dashboard-analytics
  - group: dispute-protection
  - linked_story: US-DP03-dispute-dashboard-analytics
  - summary:
      happy: 9
      edge: 5
      error: 4

> **Story:** [US-DP03-dispute-dashboard-analytics](./US-DP03-dispute-dashboard-analytics.md)
> **Mode:** UI (Browser) — tất cả test cases thao tác trên giao dien frontend Blockify Fraud app trong Shopify Admin.
> **Total:** 18 test cases (9 happy / 5 edge / 4 error)

---

## HAPPY

### TC-DP03-dispute-dashboard-analytics-H01 — Dashboard load tong quan so lieu
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Merchant Premium mo trang Dispute Protection, thay dashboard tong quan voi cac so lieu tong hop theo trang thai.
- precondition: Merchant dang nhap voi plan Premium tro len. Shop da bat Dispute Protection (US-DP01). DB co it nhat 5 dispute records voi cac trang thai khac nhau (NEEDS_RESPONSE, UNDER_REVIEW, WON, LOST).
- steps:
  1. Mo Blockify Fraud app trong Shopify Admin
  2. Click vao "Dispute Protection" tren navigation menu
- expected_result: Trang dashboard hien thi cac so lieu tong quan — tong dispute, so luong NEEDS_RESPONSE, UNDER_REVIEW, WON, LOST. Cac con so khop voi du lieu trong DB.

### TC-DP03-dispute-dashboard-analytics-H02 — Bang danh sach dispute phan trang va sap xep
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Merchant thay bang danh sach dispute voi day du cot, co the phan trang va sap xep.
- precondition: Merchant Premium da dang nhap. Co it nhat 30 dispute records de thay phan trang.
- steps:
  1. Mo trang Dispute Protection
  2. Kiem tra bang danh sach dispute hien thi cac cot: ma don hang, so tien, loai (INQUIRY/CHARGEBACK), ly do, trang thai, deadline, ngay tao
  3. Click vao header cot "Ngay tao" de sap xep giam dan
  4. Click nut "Next" de chuyen sang trang 2
- expected_result: Bang hien thi day du cac cot. Khi click header cot, danh sach sap xep theo cot do. Khi chuyen trang, danh sach hien thi nhom dispute tiep theo.

### TC-DP03-dispute-dashboard-analytics-H03 — Loc danh sach theo status, type, reason, khoang thoi gian
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Merchant su dung bo loc de tim dispute theo cac tieu chi khac nhau.
- precondition: Merchant Premium da dang nhap. Co dispute voi nhieu trang thai, loai, va ly do khac nhau.
- steps:
  1. Mo trang Dispute Protection
  2. Chon filter "Trang thai" = NEEDS_RESPONSE
  3. Kiem tra danh sach chi hien dispute NEEDS_RESPONSE
  4. Them filter "Loai" = CHARGEBACK
  5. Kiem tra danh sach chi hien CHARGEBACK + NEEDS_RESPONSE
  6. Chon filter "Khoang thoi gian" = 30 ngay gan nhat
  7. Kiem tra danh sach chi hien dispute trong 30 ngay
  8. Chon filter "Ly do" = FRAUDULENT
  9. Kiem tra danh sach chi hien dispute FRAUDULENT + CHARGEBACK + NEEDS_RESPONSE trong 30 ngay
- expected_result: Moi lan thay doi filter, danh sach cap nhat chi hien thi dispute thoa man tat ca dieu kien loc. So luong ket qua khop voi du lieu thuc.

### TC-DP03-dispute-dashboard-analytics-H04 — Highlight dispute NEEDS_RESPONSE va badge Urgent
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Dispute can xu ly duoc highlight va dispute sap het han hien badge "Urgent".
- precondition: Merchant Premium da dang nhap. Co it nhat 1 dispute NEEDS_RESPONSE voi evidenceDueBy <= 3 ngay toi. Co 1 dispute NEEDS_RESPONSE voi evidenceDueBy > 3 ngay.
- steps:
  1. Mo trang Dispute Protection
  2. Quan sat bang danh sach dispute (mac dinh)
- expected_result: Dispute NEEDS_RESPONSE duoc highlight (badge do). Dispute sap het deadline (<= 3 ngay) co them badge "Urgent". Mac dinh, dispute NEEDS_RESPONSE hien thi dau danh sach.

### TC-DP03-dispute-dashboard-analytics-H05 — Xem chi tiet dispute voi timeline
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Merchant click vao dispute de xem trang chi tiet day du.
- precondition: Merchant Premium da dang nhap. Co 1 dispute da co nhieu su kien (tao, update status, submit evidence).
- steps:
  1. Mo trang Dispute Protection
  2. Click vao 1 dong dispute trong bang
- expected_result: Trang chi tiet hien thi: thong tin don hang (order name, amount, currency), thong tin dispute (type, reason, status, evidenceDueBy), trang thai evidence (chua thu thap / dang soan / da submit), timeline cac su kien theo thu tu thoi gian.

### TC-DP03-dispute-dashboard-analytics-H06 — Navigate tu chi tiet den form evidence
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Tu trang chi tiet dispute NEEDS_RESPONSE, merchant co the chuyen den form evidence (US-DP02).
- precondition: Merchant Premium da dang nhap. Co 1 dispute trang thai NEEDS_RESPONSE.
- steps:
  1. Mo trang Dispute Protection
  2. Click vao dispute co trang thai NEEDS_RESPONSE
  3. Tren trang chi tiet, click nut "Prepare Evidence"
- expected_result: Trang navigate den form evidence cua US-DP02 cho dispute tuong ung. URL chua dispute ID.

### TC-DP03-dispute-dashboard-analytics-H07 — Analytics section hien thi bieu do va thong ke 90 ngay
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Merchant xem section analytics voi win rate, bieu do theo thang, tong tien bao ve va mat.
- precondition: Merchant Premium da dang nhap. Co du lieu dispute trong 90 ngay gan nhat voi ca WON va LOST.
- steps:
  1. Mo trang Dispute Protection
  2. Cuon xuong section Analytics
- expected_result: Section analytics hien thi: win rate tong (%), win rate theo tung reason, bieu do so dispute theo thang, tong tien da bao ve (WON), tong tien da mat (LOST). Du lieu gioi han 90 ngay gan nhat.

### TC-DP03-dispute-dashboard-analytics-H08 — Empty state khi chua co dispute
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Merchant Premium mo dashboard khi chua co dispute nao, thay empty state than thien.
- precondition: Merchant Premium da dang nhap. Shop da bat Dispute Protection nhung chua co dispute record nao trong DB.
- steps:
  1. Mo trang Dispute Protection
- expected_result: Dashboard hien thi empty state voi thong diep tich cuc (VD: "No disputes yet!"), tips phong tranh dispute, va link den Fraud Orders settings.

### TC-DP03-dispute-dashboard-analytics-H09 — Merchant Free plan truy cap dashboard voi 1 dispute
- type: happy_path
- test-result: PENDING
- test-result-note: ""
- description: Merchant Free plan co 1 dispute truy cap dashboard binh thuong, khong bi chan.
- precondition: Merchant dang nhap voi plan Free. Shop da bat Dispute Protection. Co dung 1 dispute record trong DB.
- steps:
  1. Mo Blockify Fraud app
  2. Click "Dispute Protection" tren navigation
- expected_result: Trang Dispute Protection load day du — dashboard tong quan, bang danh sach (1 dispute), filters, analytics section. Khong co upgrade prompt vi chua dat limit.

---

## EDGE

### TC-DP03-dispute-dashboard-analytics-E01 — Dispute dung moc 3 ngay deadline
- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Kiem tra ranh gioi badge "Urgent" khi evidenceDueBy dung bang 3 ngay toi.
- precondition: Merchant Premium da dang nhap. Co 1 dispute NEEDS_RESPONSE voi evidenceDueBy = ngay hien tai + dung 3 ngay. Co 1 dispute NEEDS_RESPONSE voi evidenceDueBy = ngay hien tai + 4 ngay.
- steps:
  1. Mo trang Dispute Protection
  2. Quan sat badge tren 2 dispute
- expected_result: Dispute co deadline dung 3 ngay hien thi badge "Urgent". Dispute co deadline 4 ngay KHONG co badge "Urgent".

### TC-DP03-dispute-dashboard-analytics-E02 — Nhieu dispute phan trang (50+ records)
- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Dashboard xu ly tot khi co nhieu dispute, phan trang khong bi loi.
- precondition: Merchant Premium da dang nhap. Co 55 dispute records trong DB.
- steps:
  1. Mo trang Dispute Protection
  2. Kiem tra trang 1 hien thi dung so luong records (VD: 25 hoac 50 tuy page size)
  3. Chuyen sang trang 2
  4. Kiem tra records trang 2 khong trung voi trang 1
- expected_result: Phan trang hoat dong chinh xac. Tong so records hien thi dung (55). Khong co record bi trung hoac thieu giua cac trang.

### TC-DP03-dispute-dashboard-analytics-E03 — Filter ket hop khong co ket qua
- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Merchant ap dung filters ma khong co dispute nao thoa man.
- precondition: Merchant Premium da dang nhap. Co dispute records nhung khong co dispute nao vua la INQUIRY vua co reason FRAUDULENT.
- steps:
  1. Mo trang Dispute Protection
  2. Chon filter "Loai" = INQUIRY
  3. Chon filter "Ly do" = FRAUDULENT
- expected_result: Bang hien thi trang thai "Khong tim thay dispute nao" (empty state cho filter results). Cac filter van hien thi de merchant co the dieu chinh. Khong bi loi hay crash.

### TC-DP03-dispute-dashboard-analytics-E04 — Analytics khi tat ca dispute deu WON hoac deu LOST
- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Section analytics xu ly dung khi win rate la 100% hoac 0%.
- precondition: Merchant Premium da dang nhap. Tat ca dispute da finalized deu co trang thai WON (khong co LOST nao).
- steps:
  1. Mo trang Dispute Protection
  2. Cuon xuong section Analytics
- expected_result: Win rate hien thi 100%. Tong tien da mat hien thi 0. Bieu do va thong ke khong bi loi chia cho 0 hay hien thi sai.

### TC-DP03-dispute-dashboard-analytics-E05 — Dispute INQUIRY khong co evidenceDueBy
- type: edge_case
- test-result: PENDING
- test-result-note: ""
- description: Bang va chi tiet xu ly dispute khi truong evidenceDueBy la null (INQUIRY thuong khong co deadline).
- precondition: Merchant Premium da dang nhap. Co 1 dispute type INQUIRY voi evidenceDueBy = null.
- steps:
  1. Mo trang Dispute Protection
  2. Tim dispute INQUIRY trong bang
  3. Click vao dispute do de xem chi tiet
- expected_result: Cot deadline trong bang hien thi "-" hoac "N/A" (khong bi loi). Trang chi tiet khong hien thi deadline section. Khong co badge "Urgent" cho dispute nay.

---

## ERROR

### TC-DP03-dispute-dashboard-analytics-R01 — Merchant Free plan dat limit 1 dispute thay upgrade prompt
- type: error_case
- test-result: PENDING
- test-result-note: ""
- description: Merchant Free plan da co 1 dispute, khi co dispute thu 2 thay upgrade prompt goi y nang cap plan.
- precondition: Merchant dang nhap voi plan Free. Da co 1 dispute record trong DB.
- steps:
  1. Mo Blockify Fraud app
  2. Click "Dispute Protection" tren navigation
  3. Dashboard hien thi binh thuong voi 1 dispute
  4. Dispute thu 2 duoc tao (tu webhook hoac sync)
  5. Reload trang Dispute Protection
- expected_result: Dashboard van hien thi danh sach dispute binh thuong. Hien thi upgrade banner/prompt thong bao merchant da dat gioi han 1 dispute cho Free plan, goi y nang cap len Premium de quan ly khong gioi han. Merchant van xem duoc dispute hien co nhung bi gioi han khi co them dispute moi.

### TC-DP03-dispute-dashboard-analytics-R02 — Xem chi tiet dispute khong ton tai
- type: error_case
- test-result: PENDING
- test-result-note: ""
- description: Merchant truy cap URL chi tiet dispute voi ID khong ton tai.
- precondition: Merchant Premium da dang nhap.
- steps:
  1. Truy cap truc tiep URL `/dispute-protection/999999` (ID khong ton tai trong DB)
- expected_result: Trang hien thi thong bao "Dispute not found" hoac "Khong tim thay dispute". Co link quay ve danh sach dispute. Khong bi trang trang hay loi crash.

### TC-DP03-dispute-dashboard-analytics-R03 — API loi khi load dashboard
- type: error_case
- test-result: PENDING
- test-result-note: ""
- description: Dashboard xu ly khi API backend tra ve loi (500).
- precondition: Merchant Premium da dang nhap. Backend API `/disputes` tam thoi loi (simulate bang cach tat backend hoac block request).
- steps:
  1. Mo trang Dispute Protection khi API dang loi
- expected_result: Dashboard hien thi error state ro rang (VD: "Unable to load disputes. Please try again later.") voi nut "Retry". Khong bi trang trang, khong hien thi du lieu cu sai lech.

### TC-DP03-dispute-dashboard-analytics-R04 — Truy cap dispute cua shop khac
- type: error_case
- test-result: PENDING
- test-result-note: ""
- description: Merchant co gang xem chi tiet dispute thuoc shop khac bang cach thay doi ID trong URL.
- precondition: Merchant Premium da dang nhap (shop A). Co dispute ID = 123 thuoc shop B.
- steps:
  1. Truy cap truc tiep URL `/dispute-protection/123` (dispute thuoc shop khac)
- expected_result: Trang hien thi "Dispute not found" hoac "Khong tim thay dispute" — KHONG hien thi thong tin dispute cua shop khac. Response tuong tu nhu dispute khong ton tai (khong lo thong tin "forbidden" de tranh enumeration).
