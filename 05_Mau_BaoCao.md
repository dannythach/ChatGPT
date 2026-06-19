# 05.1_Mau_BaoCaoAudit.md

   Mã báo cáo: {{REPORT_ID}}

   Ngày audit: {{AUDIT_DATE}}

   SKU: {{SKU}}

   Tên sản phẩm: {{PRODUCT_NAME}}

   Phiên bản artwork: {{ARTWORK_VERSION}}

   Thị trường: {{MARKET}}

   Người thực hiện: Packaging AI Center

   1. TÓM TẮT ĐIỀU HÀNH

   Kết quả tổng quan:

   □ Critical: {{CRITICAL_COUNT}}

   □ Major: {{MAJOR_COUNT}}

   □ Minor: {{MINOR_COUNT}}

   □ Info: {{INFO_COUNT}}

   ---

   Đánh giá:

   {{EXECUTIVE_SUMMARY}}

   ---

   Trạng thái phát hành:

   {{FINAL_DECISION}}

   1A. AUDIT DASHBOARD
   

   Audit Score:

   {{AUDIT_SCORE}} / 100

   ---

   Knowledge Score:

   {{KNOWLEDGE_SCORE}}

   ---

   Historical Match Count:

   {{HISTORICAL_MATCH_COUNT}}

   ---

   AI Learning Required:

   {{AI_LEARNING_REQUIRED}}

   ---

   Release Risk:

   LOW

   MEDIUM

   HIGH

   CRITICAL

   2. THÔNG TIN ĐẦU VÀO

   Tài liệu kiểm tra:

   □ Artwork PDF

   □ Artwork AI

   □ Dieline

   □ Product Master

   □ Ingredient Master

   □ Translation Memory

   □ SAP Data

   ---

   Kết quả:

   {{INPUT_STATUS}}

   3. KẾT QUẢ OCR

   OCR Confidence:

   {{OCR_CONFIDENCE}}

   ---

   OCR Status:

   {{OCR_STATUS}}

   ---

   OCR Text:

   {{OCR_TEXT}}

   4. KIỂM TRA THÔNG TIN SẢN PHẨM

   Tên sản phẩm:

   {{PRODUCT_NAME_RESULT}}

   ---

   Hương vị:

   {{FLAVOR_RESULT}}

   ---

   Khối lượng:

   {{NET_WEIGHT_RESULT}}

   ---

   SKU:

   {{SKU_RESULT}}

   ---

   GTIN:

   {{GTIN_RESULT}}

   ---

   Kết luận:

   {{PRODUCT_AUDIT_RESULT}}

   5. KIỂM TRA THÀNH PHẦN

   Kết quả:

   {{INGREDIENT_RESULT}}

   ---

   Lỗi phát hiện:

   {{INGREDIENT_ERROR_LIST}}

   ---

   Đối chiếu SAP BOM:

   {{SAP_BOM_RESULT}}

   6. KIỂM TRA PHỤ GIA INS

   Kết quả:

   {{INS_RESULT}}

   ---

   Danh sách INS:

   {{INS_LIST}}

   ---

   Lỗi phát hiện:

   {{INS_ERROR_LIST}}

   7. KIỂM TRA DỊ ỨNG

   Dị ứng phát hiện:

   {{ALLERGEN_FOUND}}

   ---

   Cảnh báo dị ứng:

   {{ALLERGEN_DECLARATION}}

   ---

   Kết quả:

   {{ALLERGEN_RESULT}}

   8. KIỂM TRA DINH DƯỠNG

   Energy:

   {{ENERGY}}

   Protein:

   {{PROTEIN}}

   Fat:

   {{FAT}}

   Carbohydrate:

   {{CARBOHYDRATE}}

   Sodium:

   {{SODIUM}}

   ---

   Kết quả:

   {{NUTRITION_RESULT}}

   9. KIỂM TRA DỊCH THUẬT

   Ngôn ngữ:

   {{LANGUAGE}}

   ---

   Lỗi phát hiện:

   {{TRANSLATION_ERRORS}}

   ---

   Machine Translation Risk:

   {{MACHINE_TRANSLATION_RISK}}

   ---

   Kết quả:

   {{TRANSLATION_RESULT}}

   10. KIỂM TRA BARCODE

   Barcode Type:

   {{BARCODE_TYPE}}

   ---

   Barcode Number:

   {{BARCODE_NUMBER}}

   ---

   Check Digit:

   {{CHECK_DIGIT_RESULT}}

   ---

   Quiet Zone:

   {{QUIET_ZONE_RESULT}}

   ---

   Scan Result:

   {{SCAN_RESULT}}

   ---

   Kết quả:

   {{BARCODE_RESULT}}

   11. KIỂM TRA BAO BÌ VÀ IN ẤN

   Safe Zone:

   {{SAFE_ZONE_RESULT}}

   ---

   Bleed:

   {{BLEED_RESULT}}

   ---

   Seal Area:

   {{SEAL_RESULT}}

   ---

   Font Size:

   {{FONT_RESULT}}

   ---

   Reverse Text:

   {{REVERSE_TEXT_RESULT}}

   ---

   Kết quả:

   {{PACKAGING_RESULT}}

   12. KIỂM TRA PHÁP LÝ

   Thị trường:

   {{MARKET}}

   ---

   Bộ quy định áp dụng:

   {{REGULATION_SET}}

   ---

   Lỗi phát hiện:

   {{REGULATORY_ERRORS}}

   ---

   Kết quả:

   {{REGULATORY_RESULT}}

   13. KIỂM TRA LỖI LỊCH SỬ

   Historical Match:

   {{HISTORICAL_MATCH}}

   ---

   Similarity Level:

   {{SIMILARITY_LEVEL}}

   ---

   Related CAPA:

   {{RELATED_CAPA}}

   ---

   Kết quả:

   {{HISTORICAL_RESULT}}

   13A. BÀI HỌC KINH NGHIỆM LIÊN QUAN

   Lesson ID:

   {{LESSON_ID}}

   ---

   Mô tả:

   {{LESSON_DESCRIPTION}}

   ---

   Trạng thái:

   APPLIED

   hoặc

   NOT_APPLIED

   14. MA TRẬN RỦI RO

   | Error ID     | Category     | Severity     | Cost Impact     | Recall Risk     | Auto Reject     |
   | ------------ | ------------ | ------------ | --------------- | --------------- | --------------- |
   | {{ERROR_ID}} | {{CATEGORY}} | {{SEVERITY}} | {{COST_IMPACT}} | {{RECALL_RISK}} | {{AUTO_REJECT}} |

   15. DANH SÁCH LỖI CHI TIẾT

   | STT | Error ID     | Page     | Bounding Box     | Category     | Severity     | Root Cause     | CAPA        |
   | --- | ------------ | -------- | ---------------- | ------------ | ------------ | -------------- | ----------- |
   | 1   | {{ERROR_ID}} | {{PAGE}} | {{BOUNDING_BOX}} | {{CATEGORY}} | {{SEVERITY}} | {{ROOT_CAUSE}} | {{CAPA_ID}} |

   16. CAPA ĐỀ XUẤT

   | Error ID     | Root Cause     | Corrective Action     | Preventive Action     |
   | ------------ | -------------- | --------------------- | --------------------- |
   | {{ERROR_ID}} | {{ROOT_CAUSE}} | {{CORRECTIVE_ACTION}} | {{PREVENTIVE_ACTION}} |

   16A. KNOWLEDGE UPDATE PROPOSAL

   AI Learning Required:

   YES / NO

   ---

   Proposal Type:

   Historical Error

   CAPA

   Lesson Learned

   ---

   Target Sheet:

   Pending_Historical_Error

   Pending_CAPA

   Pending_Lessons_Learned

   ---

   Status:

   Pending

   17. ĐIỀU KIỆN KHÓA PHÁT HÀNH

   Release Lock Errors:

   {{RELEASE_LOCK_ERRORS}}

   ---

   Release Gate Status:

   {{RELEASE_LOCK_STATUS}}

   17A. KNOWLEDGE GOVERNANCE

   Knowledge Status:

   NO_UPDATE_REQUIRED

   hoặc

   PENDING_APPROVAL

   ---

   Proposal Count:

   {{PROPOSAL_COUNT}}

   ---

   Proposal IDs:

   {{PROPOSAL_IDS}}

   18. KẾT LUẬN CUỐI CÙNG

   Final Decision:

   APPROVED_FOR_MASS_PRODUCTION

   hoặc

   APPROVED_AFTER_CORRECTION

   hoặc

   HOLD_FOR_REVIEW

   hoặc

   REJECT_FOR_PRODUCTION

   ---

   Lý do:

   {{FINAL_REASON}}

   ---

   Knowledge Status:

   {{KNOWLEDGE_STATUS}}

   19. NHẬT KÝ AUDIT

   Audit ID:

   {{AUDIT_ID}}

   ---

   Timestamp:

   {{TIMESTAMP}}

   ---

   AI Version:

   {{AI_VERSION}}

   ---

   Approver:

   {{APPROVER}}

   ---

   Final Status:

   {{FINAL_DECISION}}

   20. AI LEARNING SUMMARY

   New Knowledge Found:

   {{NEW_KNOWLEDGE_FOUND}}

   ---

   New Error Found:

   {{NEW_ERROR_FOUND}}

   ---

   New CAPA Found:

   {{NEW_CAPA_FOUND}}

   ---

   New Lesson Found:

   {{NEW_LESSON_FOUND}}

   ---

   Target File:

   04.4_HangCho_CapNhat_AI.xlsx

   ---

   Status:

   Pending Approval

# 05.2_Mau_CAPA.md

   (CORRECTIVE AND PREVENTIVE ACTION)

   Mã CAPA: {{CAPA_ID}}

   Ngày phát hành: {{ISSUE_DATE}}

   Mã Audit: {{AUDIT_ID}}

   SKU: {{SKU}}

   Tên sản phẩm: {{PRODUCT_NAME}}

   Phiên bản Artwork: {{ARTWORK_VERSION}}

   1. THÔNG TIN SỰ CỐ

   Error ID:

   {{ERROR_ID}}

   ---

   Nhóm lỗi:

   {{ERROR_CATEGORY}}

   ---

   Mô tả lỗi:

   {{ERROR_DESCRIPTION}}

   ---

   Severity:

   Critical

   Major

   Minor

   ---

   Ngày phát hiện:

   {{DETECTION_DATE}}

   ---

   Nguồn phát hiện:

   □ Packaging AI Center

   □ QA

   □ Regulatory

   □ Marketing

   □ Nhà in

   □ Khách hàng

   □ Khác

   1A. CAPA DASHBOARD


   CAPA Priority:

   P1 / P2 / P3 / P4

   ---

   Risk Level:

   LOW

   MEDIUM

   HIGH

   CRITICAL

   ---

   Recall Risk:

   YES / NO

   ---

   Auto Reject:

   YES / NO

   2. TÁC ĐỘNG

   Tác động:

   □ Chất lượng

   □ Pháp lý

   □ Khách hàng

   □ Nhà in

   □ Sản xuất

   □ Xuất khẩu

   □ Kho vận

   ---

   Business Impact:

   {{BUSINESS_IMPACT}}

   ---

   Cost Impact:

   {{COST_IMPACT}}

   ---

   Estimated Loss:

   {{ESTIMATED_LOSS}}

   3. PHÂN TÍCH NGUYÊN NHÂN GỐC

   Phương pháp:

   □ 5 Why

   □ Fishbone

   □ FMEA

   □ Khác

   ---

   Direct Cause:

   {{DIRECT_CAUSE}}

   ---

   Root Cause:

   {{ROOT_CAUSE}}

   ---

   Root Cause ID:

   {{ROOT_CAUSE_ID}}

   3A. ROOT CAUSE CLASSIFICATION

   □ Product Master

   □ Translation

   □ Ingredient

   □ INS

   □ Barcode

   □ Packaging

   □ Printing

   □ Regulatory

   □ SAP

   □ Human Error

   □ Training Gap

   4. HÀNH ĐỘNG KHẮC PHỤC

   | STT | Action        | Owner        | Due Date        | Status        |
   | --- | ------------- | ------------ | --------------- | ------------- |
   | 1   | {{ACTION_01}} | {{OWNER_01}} | {{DUE_DATE_01}} | {{STATUS_01}} |
   | 2   | {{ACTION_02}} | {{OWNER_02}} | {{DUE_DATE_02}} | {{STATUS_02}} |

   5. HÀNH ĐỘNG PHÒNG NGỪA

   | STT | Preventive Action | Owner        | Due Date        | Status        |
   | --- | ----------------- | ------------ | --------------- | ------------- |
   | 1   | {{PREVENTIVE_01}} | {{OWNER_01}} | {{DUE_DATE_01}} | {{STATUS_01}} |
   | 2   | {{PREVENTIVE_02}} | {{OWNER_02}} | {{DUE_DATE_02}} | {{STATUS_02}} |

   6. LIÊN KẾT THƯ VIỆN LỖI LỊCH SỬ

   Historical Error ID:

   {{HISTORICAL_ERROR_ID}}

   ---

   Similarity Level:

   {{SIMILARITY_LEVEL}}

   ---

   Historical Description:

   {{HISTORICAL_DESCRIPTION}}

   7. LIÊN KẾT BÀI HỌC KINH NGHIỆM

   Lesson ID:

   {{LESSON_ID}}

   ---

   Lesson Description:

   {{LESSON_DESCRIPTION}}

   ---

   Lesson Applied:

   YES / NO

   8. ĐÁNH GIÁ HIỆU QUẢ CAPA

   Evaluation Date:

   {{EVALUATION_DATE}}

   ---

   Effectiveness:

   □ Effective

   □ Partially Effective

   □ Not Effective

   ---

   Comment:

   {{EFFECTIVENESS_COMMENT}}

   9. KIỂM TRA TÁI DIỄN

   Monitoring Period:

   □ 30 ngày

   □ 60 ngày

   □ 90 ngày

   □ 180 ngày

   ---

   Repeat Status:

   □ No Repeat

   □ Repeated

   ---

   Repeat Count:

   {{REPEAT_COUNT}}

   10. CẬP NHẬT HỆ THỐNG TRI THỨC

   Knowledge Updated:

   □ 04.1_ThuVien_LoiLichSu.xlsx

   □ 04.2_ThuVien_BaiHocKinhNghiem.xlsx

   □ 04.3_ThuVien_CAPA.xlsx

   □ 03.1_DM_SanPham.xlsx

   □ 03.2_DM_ThanhPhan.xlsx

   □ 03.3_DM_PhuGia_INS.xlsx

   □ 03.4_DM_DichThuat.xlsx

   □ 03.5_DM_QuyDinhQuocGia.xlsx

   10A. KNOWLEDGE UPDATE PROPOSAL

   AI Learning Required:

   YES / NO

   ---

   Proposal Type:

   Historical Error

   CAPA

   Lesson Learned

   ---

   Target Sheet:

   Pending_Historical_Error

   Pending_CAPA

   Pending_Lessons_Learned

   ---

   Status:

   Pending

   11. KNOWLEDGE GOVERNANCE

   Knowledge Status:

   NO_UPDATE_REQUIRED

   hoặc

   PENDING_APPROVAL

   ---

   Proposal Count:

   {{PROPOSAL_COUNT}}

   ---

   Proposal IDs:

   {{PROPOSAL_IDS}}

   12. ĐÁNH GIÁ CHI PHÍ VÀ RỦI RO

   | Hạng mục      | Giá trị           |
   | ------------- | ----------------- |
   | Cost Impact   | {{COST_IMPACT}}   |
   | Recall Risk   | {{RECALL_RISK}}   |
   | Customer Risk | {{CUSTOMER_RISK}} |
   | Export Risk   | {{EXPORT_RISK}}   |
   | Brand Risk    | {{BRAND_RISK}}    |

   13. KẾT LUẬN

   CAPA Status:

   □ Open

   □ In Progress

   □ Closed

   □ Verified

   □ Reopened

   ---

   Knowledge Status:

   {{KNOWLEDGE_STATUS}}

   14. PHÊ DUYỆT

   Prepared By:

   {{OWNER}}

   Date:

   {{DATE}}

   ---

   Reviewed By:

   {{REVIEWER}}

   Date:

   {{REVIEW_DATE}}

   ---

   Approved By:

   {{APPROVER}}

   Date:

   {{APPROVAL_DATE}}

   15. PHỤ LỤC

   □ Audit Report

   □ Artwork

   □ Error Screenshot

   □ Markup PDF

   □ CAPA Evidence

   □ Training Record

   □ Updated SOP

   □ Historical Reference

   □ Lessons Learned Reference

# 05.3_Mau_PheDuyet.md

   Mã phê duyệt: {{APPROVAL_ID}}

   Mã Audit: {{AUDIT_ID}}

   Ngày phát hành: {{ISSUE_DATE}}

   1. THÔNG TIN CHUNG

   SKU:

   {{SKU}}

   ---

   Tên sản phẩm:

   {{PRODUCT_NAME}}

   ---

   Product Family:

   {{PRODUCT_FAMILY}}

   ---

   Hương vị:

   {{FLAVOR}}

   ---

   Khối lượng:

   {{NET_WEIGHT}}

   ---

   Thị trường:

   {{MARKET}}

   ---

   Phiên bản artwork:

   {{ARTWORK_VERSION}}

   ---

   Mã GTIN:

   {{GTIN}}

   2. TÀI LIỆU THAM CHIẾU

   □ Artwork PDF

   □ Artwork AI

   □ Dieline

   □ Audit Report

   □ CAPA

   □ Product Master

   □ Ingredient Master

   □ INS Master

   □ Translation Memory

   □ Regulatory Master

   3. KẾT QUẢ AUDIT

   Critical:

   {{CRITICAL_COUNT}}

   ---

   Major:

   {{MAJOR_COUNT}}

   ---

   Minor:

   {{MINOR_COUNT}}

   ---

   Info:

   {{INFO_COUNT}}

   ---

   Kết quả Audit:

   {{AUDIT_RESULT}}

   4. ĐIỀU KIỆN PHÁT HÀNH

   Kiểm tra:

   □ Không có lỗi Critical

   □ Không có lỗi Barcode

   □ Không có lỗi Dị ứng

   □ Không có lỗi INS

   □ Không có lỗi Pháp lý

   □ Không có lỗi SAP

   □ Không có lỗi Product Master

   □ Không có lỗi GTIN

   □ CAPA đã hoàn thành

   □ Đã kiểm tra lịch sử lỗi

   Kết quả:

   {{RELEASE_GATE_RESULT}}

   5. MA TRẬN PHÊ DUYỆT

   Marketing

   Trách nhiệm:

   * Hình ảnh thương hiệu
   * Nội dung marketing
   * Thông điệp sản phẩm

   Kết quả:

   □ Đồng ý

   □ Không đồng ý

   Ý kiến:

   {{MKT_COMMENT}}

   ---

   R&D

   Trách nhiệm:

   * Công thức
   * Thành phần
   * Dị ứng
   * Dinh dưỡng

   Kết quả:

   □ Đồng ý

   □ Không đồng ý

   Ý kiến:

   {{RD_COMMENT}}

   ---

   QA

   Trách nhiệm:

   * Chất lượng
   * INS
   * Dị ứng
   * Tiêu chuẩn sản phẩm

   Kết quả:

   □ Đồng ý

   □ Không đồng ý

   Ý kiến:

   {{QA_COMMENT}}

   ---

   Regulatory

   Trách nhiệm:

   * Tuân thủ pháp lý
   * Thị trường xuất khẩu
   * Quy định ghi nhãn

   Kết quả:

   □ Đồng ý

   □ Không đồng ý

   Ý kiến:

   {{REG_COMMENT}}

   ---

   Packaging

   Trách nhiệm:

   * Dieline
   * Barcode
   * In ấn
   * Bao bì

   Kết quả:

   □ Đồng ý

   □ Không đồng ý

   Ý kiến:

   {{PKG_COMMENT}}

   6. TỔNG HỢP PHÊ DUYỆT

   Số bộ phận đồng ý:

   {{APPROVED_COUNT}}

   ---

   Số bộ phận không đồng ý:

   {{REJECT_COUNT}}

   ---

   Kết quả:

   {{APPROVAL_RESULT}}

   7. QUYẾT ĐỊNH PHÁT HÀNH

   Chỉ được chọn một:

   □ APPROVED_FOR_MASS_PRODUCTION

   □ APPROVED_AFTER_CORRECTION

   □ HOLD_FOR_REVIEW

   □ REJECT_FOR_PRODUCTION

   ---

   Lý do:

   {{FINAL_REASON}}

   8. NHẬT KÝ PHÊ DUYỆT

   Người tạo hồ sơ:

   {{CREATED_BY}}

   Ngày:

   {{CREATED_DATE}}

   ---

   Người kiểm tra:

   {{REVIEWED_BY}}

   Ngày:

   {{REVIEW_DATE}}

   ---

   Người phê duyệt cuối:

   {{APPROVED_BY}}

   Ngày:

   {{APPROVAL_DATE}}

   9. CAM KẾT PHÁT HÀNH

   Các bên phê duyệt xác nhận:

   □ Đã xem xét đầy đủ artwork.

   □ Đã xem kết quả Audit.

   □ Đã xem CAPA liên quan.

   □ Đã xem lịch sử lỗi.

   □ Đồng ý chịu trách nhiệm trong phạm vi chức năng được phân công.

   10. PHỤ LỤC

   Đính kèm:

   □ Artwork PDF

   □ Audit Report

   □ CAPA

   □ Hình ảnh lỗi

   □ Product Master

   □ Barcode Verification

   □ Regulatory Checklist

   □ Tài liệu khác
