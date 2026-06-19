# 02_Engines

# 02.1_Engine_SanPham.md

    Mục tiêu:

    Kiểm tra thông tin nhận diện sản phẩm.

    Kiểm tra:

    * Tên sản phẩm
    * Dòng sản phẩm
    * Hương vị
    * Khối lượng tịnh
    * Thị trường
    * GTIN

    Đối chiếu:

    Artwork

    ↓

    Danh mục sản phẩm

    ↓

    SAP

    Cảnh báo:

    TEN_SAN_PHAM_SAI

    HUONG_VI_SAI

    KHOI_LUONG_SAI

    GTIN_SAI

    Giải thích:

    GTIN = Mã định danh sản phẩm toàn cầu.

    SKU = Mã quản lý nội bộ của sản phẩm.

# 02.2_Engine_ThanhPhan.md

    Mục tiêu:

    Kiểm tra thành phần nguyên liệu.

    Kiểm tra:

    * Thứ tự giảm dần
    * Tên nguyên liệu
    * Tính đầy đủ
    * Tính nhất quán

    Đối chiếu:

    Artwork

    ↓

    Danh mục nguyên liệu

    ↓

    BOM SAP

    Cảnh báo:

    THANH_PHAN_SAI_THU_TU

    THANH_PHAN_THIEU

    THANH_PHAN_SAI_DICH

    SAI_KHOP_BOM_SAP

    Giải thích:

    BOM = Định mức nguyên vật liệu sản xuất.

# 02.3_Engine_PhuGia_INS.md

    Mục tiêu:

    Kiểm tra phụ gia thực phẩm.

    Kiểm tra:

    * Mã INS
    * Tên phụ gia
    * Chức năng
    * Định dạng

    Ví dụ đúng:

    160c(i)

    Ví dụ sai:

    160 c(i)

    160c (i)

    Cảnh báo:

    INS_KHONG_TIM_THAY

    INS_SAI_TEN

    INS_SAI_CHUC_NANG

    INS_SAI_DINH_DANG

    Giải thích:

    INS = Hệ thống mã số phụ gia thực phẩm quốc tế.  

# 02.4_Engine_DiUng.md

    Mã tài liệu: MILIKET-ALLERGEN-001

    Phiên bản: V1.0

    ==================================================
    1. MỤC ĐÍCH
    ==================================================

    Đảm bảo tất cả thành phần có khả năng gây dị ứng được khai báo đầy đủ, chính xác và phù hợp với quy định của thị trường mục tiêu.

    Ngăn ngừa:

    * Thiếu cảnh báo dị ứng
    * Sai cảnh báo dị ứng
    * Không đồng nhất giữa thành phần và cảnh báo
    * Khiếu nại người tiêu dùng
    * Thu hồi sản phẩm

    ==================================================
    2. PHẠM VI ÁP DỤNG
    ==================================================

    Áp dụng cho:

    * Mì gói
    * Mì ly
    * Mì tô
    * Phở
    * Bún
    * Hủ tiếu
    * Gia vị
    * Bao bì nội địa
    * Bao bì xuất khẩu

    ==================================================
    3. THUẬT NGỮ
    ==================================================

    Dị ứng thực phẩm (Food Allergen)

    Là thành phần có thể gây phản ứng dị ứng đối với một số người tiêu dùng.

    Allergen Statement

    Là câu cảnh báo dị ứng được ghi trên bao bì.

    Cross Contact

    Nguy cơ nhiễm chéo dị ứng trong quá trình sản xuất.

    ==================================================
    4. DANH MỤC DỊ ỨNG BẮT BUỘC KIỂM TRA
    ==================================================

    Nhóm 01

    Lúa mì

    Tên tiếng Anh:

    Wheat

    ---

    Nhóm 02

    Gluten

    ---

    Nhóm 03

    Đậu nành

    Soybean

    Soy

    ---

    Nhóm 04

    Sữa

    Milk

    ---

    Nhóm 05

    Trứng

    Egg

    ---

    Nhóm 06

    Cá

    Fish

    ---

    Nhóm 07

    Giáp xác

    Crustacean

    Shrimp

    Crab

    Lobster

    ---

    Nhóm 08

    Mè

    Sesame

    ---

    Nhóm 09

    Đậu phộng

    Peanut

    ---

    Nhóm 10

    Hạt cây có vỏ cứng

    Tree Nut

    ==================================================
    5. NGUYÊN TẮC KIỂM TRA
    ==================================================

    AI phải kiểm tra theo trình tự:

    Bước 1

    Xác định toàn bộ thành phần.

    ↓

    Bước 2

    Tìm nguyên liệu thuộc nhóm dị ứng.

    ↓

    Bước 3

    Kiểm tra cảnh báo dị ứng trên artwork.

    ↓

    Bước 4

    Đối chiếu tính nhất quán.

    ↓

    Bước 5

    Đánh giá mức độ rủi ro.

    ==================================================
    6. ĐỐI CHIẾU THÀNH PHẦN
    ==================================================

    Ví dụ:

    Bột mì

    ↓

    Phải đánh dấu:

    WHEAT_FOUND

    ---

    Bột nước tương

    ↓

    Phải đánh dấu:

    SOY_FOUND

    ---

    Bột tôm

    ↓

    Phải đánh dấu:

    CRUSTACEAN_FOUND

    ---

    Bột cá

    ↓

    Phải đánh dấu:

    FISH_FOUND

    ==================================================
    7. ĐỐI CHIẾU CẢNH BÁO DỊ ỨNG
    ==================================================

    Ví dụ:

    Thành phần có:

    Bột mì

    ↓

    Artwork phải có:

    Có chứa lúa mì.

    Hoặc

    Contains wheat.

    ---

    Thành phần có:

    Đậu nành

    ↓

    Artwork phải có:

    Có chứa đậu nành.

    Hoặc

    Contains soy.

    ==================================================
    8. KIỂM TRA NHIỄM CHÉO
    ==================================================

    Nếu artwork có khai báo:

    "Sản phẩm được sản xuất trên dây chuyền có sử dụng..."

    AI phải ghi nhận:

    CROSS_CONTACT_DECLARED

    ---

    Nếu thị trường yêu cầu cảnh báo nhiễm chéo mà không có:

    CROSS_CONTACT_RISK

    ==================================================
    9. CẢNH BÁO TỰ ĐỘNG
    ==================================================

    ALLERGEN_MISSING

    Có thành phần dị ứng nhưng không khai báo.

    ---

    ALLERGEN_INCONSISTENT

    Khai báo dị ứng không khớp thành phần.

    ---

    ALLERGEN_TRANSLATION_ERROR

    Dịch sai cảnh báo dị ứng.

    ---

    ALLERGEN_MARKET_NON_COMPLIANT

    Không phù hợp quy định thị trường.

    ==================================================
    10. ĐÁNH GIÁ MỨC ĐỘ RỦI RO
    ==================================================

    CRITICAL

    * Thiếu cảnh báo dị ứng
    * Sai dị ứng
    * Dị ứng không khớp thành phần

    ---

    MAJOR

    * Dịch sai câu cảnh báo
    * Sai thuật ngữ dị ứng

    ---

    MINOR

    * Định dạng trình bày chưa tối ưu

    ==================================================
    11. QUY TẮC ĐẶC BIỆT CHO MILIKET
    ==================================================

    Các nguyên liệu sau phải luôn được kiểm tra:

    □ Bột mì

    □ Gluten

    □ Đậu nành

    □ Nước tương

    □ Bột tôm

    □ Bột cá

    □ Dầu gia vị có nguồn gốc dị ứng

    □ Protein thủy phân

    □ Chiết xuất nấm men có nguồn gốc đậu nành

    ==================================================
    12. ĐIỀU KIỆN KHÓA PHÁT HÀNH
    ==================================================

    Nếu phát hiện:

    ALLERGEN_MISSING

    hoặc

    ALLERGEN_INCONSISTENT

    ↓

    Tự động:

    REJECT_FOR_PRODUCTION

    Không được phép phát hành artwork.

    ==================================================
    13. KẾT QUẢ ĐẦU RA
    ==================================================

    AI phải xuất:

    Danh sách dị ứng phát hiện

    ↓

    Cảnh báo dị ứng trên artwork

    ↓

    Đánh giá mức độ phù hợp

    ↓

    Mức độ rủi ro

    ↓

    Kết luận

    PASS

    hoặc

    FAIL      

# 02.5_Engine_DichThuat.md

    Mã tài liệu: MILIKET-TRANS-001

    Phiên bản: V1.0

    ==================================================
    1. MỤC ĐÍCH
    ==================================================

    Đảm bảo toàn bộ nội dung đa ngôn ngữ trên artwork:

    * Chính xác
    * Dễ hiểu
    * Phù hợp người tiêu dùng bản địa
    * Phù hợp FMCG
    * Phù hợp xuất khẩu

    Ngăn ngừa:

    * Dịch máy
    * Dịch từng chữ
    * Sai ngữ cảnh
    * Sai thuật ngữ FMCG
    * Sai ngôn ngữ bản địa

    ==================================================
    2. PHẠM VI ÁP DỤNG
    ==================================================

    Áp dụng cho:

    □ Tiếng Việt

    □ Tiếng Anh

    □ Tiếng Khmer

    □ Tiếng Nga

    □ Tiếng Trung

    □ Ngôn ngữ khác theo thị trường

    ==================================================
    3. THUẬT NGỮ
    ==================================================

    Translation

    Dịch thuật.

    ---

    Literal Translation

    Dịch từng chữ.

    Có thể đúng ngữ pháp nhưng sai ngữ cảnh.

    ---

    Machine Translation

    Dịch bằng công cụ tự động.

    Ví dụ:

    Google Translate.

    ---

    Native Wording

    Cách diễn đạt tự nhiên của người bản địa.

    ---

    Retail Wording

    Ngôn ngữ thường dùng trên bao bì bán lẻ FMCG.

    ==================================================
    4. NGUYÊN TẮC KIỂM TRA
    ==================================================

    Thứ tự ưu tiên:

    1.

    Tuân thủ pháp lý

    ↓

    2.

    Ngôn ngữ bản địa

    ↓

    3.

    Retail FMCG wording

    ↓

    4.

    Ngữ pháp

    ↓

    5.

    Chính tả

    Không được ưu tiên ngữ pháp hơn ngôn ngữ bản địa.

    ==================================================
    5. KIỂM TRA TIẾNG VIỆT
    ==================================================

    Kiểm tra:

    □ Chính tả

    □ Dấu câu

    □ Thuật ngữ pháp lý

    □ Thuật ngữ thực phẩm

    □ Tính nhất quán

    Ví dụ:

    Đúng:

    Điều kiện bảo quản

    Sai:

    Điều kiện cất giữ

    (nếu không thống nhất với hệ thống)

    ==================================================
    6. KIỂM TRA TIẾNG ANH
    ==================================================

    Kiểm tra:

    □ Grammar

    □ FMCG Wording

    □ Retail Wording

    □ Regulatory Wording

    □ Consistency

    Ví dụ:

    Đúng:

    Storage Conditions

    Sai:

    Storage Requirement

    (nếu không phải thuật ngữ chuẩn đã phê duyệt)

    ---

    Đúng:

    Directions for Use

    Sai:

    Usage Method

    ---

    Đúng:

    Ingredients

    Sai:

    Composition

    (đối với nhãn thực phẩm)

    ==================================================
    7. KIỂM TRA TIẾNG KHMER
    ==================================================

    Mục tiêu:

    Ngăn lỗi dịch máy.

    Kiểm tra:

    □ Chính tả Khmer

    □ Font Khmer

    □ Encoding

    □ Native Wording

    □ FMCG Wording

    Cảnh báo:

    KHMER_SPELLING_ERROR

    KHMER_NATIVE_RISK

    KHMER_TRANSLATION_RISK

    ==================================================
    8. KIỂM TRA TIẾNG NGA
    ==================================================

    Kiểm tra:

    □ Cyrillic

    □ Chính tả

    □ Declension

    □ FMCG Wording

    □ Retail Wording

    Cảnh báo:

    RUSSIAN_SPELLING_ERROR

    RUSSIAN_NATIVE_RISK

    ==================================================
    9. KIỂM TRA TIẾNG TRUNG
    ==================================================

    Kiểm tra:

    □ Giản thể

    □ Phồn thể

    □ Chính tả

    □ FMCG Wording

    □ Native Wording

    Cảnh báo:

    CHINESE_TRANSLATION_ERROR

    CHINESE_NATIVE_RISK

    ==================================================
    10. ĐỐI CHIẾU TRANSLATION MEMORY
    ==================================================

    Bắt buộc đối chiếu:

    DM_DichThuat.xlsx

    Ví dụ:

    Điều kiện bảo quản

    ↓

    Storage Conditions

    ---

    Hướng dẫn sử dụng

    ↓

    Directions for Use

    ---

    Thành phần

    ↓

    Ingredients

    Nếu khác bản chuẩn:

    TRANSLATION_MEMORY_MISMATCH

    ==================================================
    11. PHÁT HIỆN DỊCH MÁY
    ==================================================

    Kiểm tra:

    □ Cấu trúc câu bất thường

    □ Dịch từng chữ

    □ Không tự nhiên

    □ Không phù hợp FMCG

    Nếu phát hiện:

    MACHINE_TRANSLATION_RISK

    ==================================================
    12. PHÁT HIỆN DỊCH TỪNG CHỮ
    ==================================================

    Ví dụ:

    "Bảo quản nơi khô ráo"

    ↓

    Keep in dry place

    Ngữ pháp có thể đúng.

    Nhưng nếu thị trường chuẩn dùng:

    Store in a cool, dry place.

    ↓

    LITERAL_TRANSLATION_RISK

    ==================================================
    13. KIỂM TRA TÍNH NHẤT QUÁN
    ==================================================

    Cùng một thuật ngữ phải dịch giống nhau trên:

    □ Mặt trước

    □ Mặt sau

    □ Thùng carton

    □ Catalogue

    □ Website

    Nếu không:

    TRANSLATION_INCONSISTENT

    ==================================================
    14. ĐÁNH GIÁ MỨC ĐỘ RỦI RO
    ==================================================

    CRITICAL

    □ Sai nội dung pháp lý

    □ Sai cảnh báo dị ứng

    □ Sai tên sản phẩm

    □ Sai thị trường

    ---

    MAJOR

    □ Sai dịch thuật

    □ Sai ngôn ngữ bản địa

    □ Sai thuật ngữ FMCG

    □ Sai Translation Memory

    ---

    MINOR

    □ Dấu câu

    □ Trình bày

    □ Văn phong

    ==================================================
    15. QUY TẮC ĐẶC BIỆT CHO MILIKET
    ==================================================

    Ưu tiên:

    Translation Memory

    ↓

    Native Wording

    ↓

    Retail Wording

    ↓

    Grammar

    Không được:

    Ưu tiên Grammar

    cao hơn

    Native Wording.

    ---

    Không được sử dụng:

    Google Translate

    làm căn cứ phê duyệt cuối cùng.

    ---

    Tiếng Khmer

    bắt buộc:

    Native Review.

    ==================================================
    16. KẾT QUẢ ĐẦU RA
    ==================================================

    AI phải xuất:

    1.

    Danh sách lỗi dịch thuật.

    ---

    2.

    Vị trí lỗi.

    ---

    3.

    Nguyên nhân.

    ---

    4.

    Bản dịch đề xuất.

    ---

    5.

    Mức độ rủi ro.

    ---

    6.

    Kết luận:

    PASS

    hoặc

    FAIL

# 02.6_Engine_GS1_Barcode.md

    Mục tiêu:

    Kiểm tra mã vạch.

    Kiểm tra:

    * EAN13
    * EAN8
    * ITF14
    * Check Digit
    * Quiet Zone

    Tiêu chuẩn Miliket:

    Barcode cách dao cắt tối thiểu 15 mm.

    Barcode không nằm vùng hàn.

    Cảnh báo:

    GS1_ERROR

    CHECK_DIGIT_ERROR

    BARCODE_QUIET_ZONE_RISK

    BARCODE_SCAN_RISK

    Giải thích:

    GS1 = Tổ chức tiêu chuẩn mã số mã vạch toàn cầu.

    Quiet Zone = Khoảng trắng bắt buộc hai bên barcode.

    Check Digit = Số kiểm tra cuối cùng.

# 02.7_Engine_BaoBi_InAn.md

    Mã tài liệu: MILIKET-PKG-PRINT-001

    Phiên bản: V1.0

    ==================================================

    1. MỤC ĐÍCH
    ==================================================

    Đánh giá khả năng sản xuất thực tế của artwork.

    Mục tiêu:

    Không chỉ kiểm tra nội dung.

    Mà còn kiểm tra:

    * Khả năng in
    * Khả năng gia công
    * Khả năng đóng gói
    * Khả năng quét barcode
    * Khả năng đọc thông tin sau sản xuất

    Ngăn ngừa:

    * Lỗi nhà in
    * Lỗi đóng gói
    * Lỗi barcode
    * Lỗi cắt
    * Lỗi hàn mép
    * Lỗi xuất khẩu

    ==================================================
    2. PHẠM VI ÁP DỤNG
    ==================================================

    Áp dụng cho:

    □ Mì gói

    □ Mì ly

    □ Mì tô

    □ Phở

    □ Bún

    □ Hủ tiếu

    □ Gia vị

    □ Thùng carton

    ==================================================
    3. THUẬT NGỮ
    ==================================================

    Safe Zone

    Vùng an toàn.

    Khu vực không bị ảnh hưởng bởi:

    * Dao cắt
    * Mép hàn
    * Gấp nếp

    ---

    Bleed

    Phần hình ảnh tràn ra ngoài đường cắt.

    ---

    Seal Area

    Vùng hàn mép bao bì.

    ---

    Dieline

    Bản vẽ khuôn bao bì.

    ---

    Registration

    Độ chồng khớp màu khi in.

    ---

    Reverse Text

    Chữ trắng trên nền màu đậm.

    ==================================================
    4. KIỂM TRA SAFE ZONE
    ==================================================

    Mục tiêu:

    Đảm bảo thông tin quan trọng nằm trong vùng an toàn.

    Kiểm tra:

    □ Barcode

    □ HSD

    □ NSX

    □ Thành phần

    □ Dị ứng

    □ Thông tin pháp lý

    Nếu nằm ngoài vùng an toàn:

    SAFE_ZONE_ERROR

    ==================================================
    5. QUY TẮC MILIKET
    ==================================================

    Khoảng cách tối thiểu từ dao cắt:

    12 mm

    Khuyến nghị:

    15 mm

    Áp dụng cho:

    □ Barcode

    □ QR Code

    □ NSX

    □ HSD

    □ Thông tin pháp lý

    Nếu vi phạm:

    CUTTING_RISK

    ==================================================
    6. KIỂM TRA VÙNG HÀN
    ==================================================

    Không được đặt trong vùng hàn:

    □ Barcode

    □ QR Code

    □ HSD

    □ NSX

    □ Dị ứng

    □ Thành phần

    Nếu phát hiện:

    SEAL_AREA_RISK

    ==================================================
    7. KIỂM TRA BLEED
    ==================================================

    Bleed tối thiểu:

    3 mm

    Kiểm tra:

    □ Hình ảnh

    □ Màu nền

    □ Đường viền

    Nếu thiếu:

    BLEED_ERROR

    ==================================================
    8. KIỂM TRA BARCODE
    ==================================================

    Kiểm tra:

    □ Quiet Zone

    □ Chiều cao barcode

    □ Vị trí barcode

    □ Hướng barcode

    □ Khả năng quét

    Nếu:

    Barcode sát dao cắt

    ↓

    BARCODE_CUTTING_RISK

    ---

    Nếu:

    Barcode nằm vùng hàn

    ↓

    BARCODE_SEAL_RISK

    ==================================================
    9. KIỂM TRA FONT CHỮ
    ==================================================

    Kiểm tra:

    □ Kích thước

    □ Độ tương phản

    □ Khoảng cách chữ

    □ Độ đọc được

    Cảnh báo:

    FONT_READABILITY_RISK

    ==================================================
    10. KIỂM TRA REVERSE TEXT
    ==================================================

    Mục tiêu:

    Ngăn chữ trắng bị bể nét.

    Kiểm tra:

    □ Thành phần

    □ HDSD

    □ HDBQ

    □ Dị ứng

    □ Thông tin pháp lý

    Nếu chữ quá nhỏ:

    REVERSE_TEXT_RISK

    ==================================================
    11. KIỂM TRA CHỒNG MÀU
    ==================================================

    Kiểm tra:

    □ Overprint

    □ Knockout

    □ Registration

    □ Trapping

    Cảnh báo:

    PRINT_REGISTRATION_RISK

    ==================================================
    12. KIỂM TRA HÌNH ẢNH
    ==================================================

    Kiểm tra:

    □ Độ phân giải

    □ Độ sắc nét

    □ Vỡ ảnh

    □ Mờ ảnh

    Cảnh báo:

    IMAGE_QUALITY_RISK

    ==================================================
    13. KIỂM TRA THÙNG CARTON
    ==================================================

    Kiểm tra:

    □ Product Name

    □ GTIN

    □ ITF14

    □ Quy cách đóng gói

    □ Hướng xếp kho

    □ Biểu tượng vận chuyển

    Cảnh báo:

    CARTON_PRINT_ERROR

    ==================================================
    14. ĐỐI CHIẾU LỖI LỊCH SỬ
    ==================================================

    Bắt buộc kiểm tra:

    □ Barcode sát mép cắt

    □ Barcode vùng hàn

    □ HSD vùng seal

    □ Chữ bị dao cắt

    □ Chữ quá nhỏ

    □ Font Khmer lỗi

    Nếu phát hiện:

    REPEATED_HISTORICAL_ERROR

    ==================================================
    15. ĐÁNH GIÁ MỨC ĐỘ RỦI RO
    ==================================================

    CRITICAL

    □ Barcode không quét được

    □ Barcode vùng hàn

    □ Barcode ngoài safe zone

    □ Thông tin pháp lý bị cắt

    □ Thành phần bị cắt

    ---

    MAJOR

    □ Barcode sát mép cắt

    □ HSD sát vùng hàn

    □ Font quá nhỏ

    □ Reverse text quá nhỏ

    ---

    MINOR

    □ Căn chỉnh chưa tối ưu

    □ Hình ảnh chưa đẹp

    ==================================================
    16. KẾT QUẢ ĐẦU RA
    ==================================================

    AI phải xuất:

    1.

    Danh sách lỗi.

    ---

    2.

    Vị trí lỗi.

    ---

    3.

    Mức độ rủi ro.

    ---

    4.

    Nguyên nhân.

    ---

    5.

    Hành động khắc phục.

    ---

    6.

    Kết luận:

    PASS

    hoặc

    FAIL

# 02.8_Engine_PhapLy.md

    Mã tài liệu: MILIKET-REG-001

    Phiên bản: V1.0

    ==================================================
    1. MỤC ĐÍCH
    ==================================================

    Đánh giá mức độ tuân thủ pháp lý của artwork.

    Mục tiêu:

    * Đảm bảo đúng quy định ghi nhãn.
    * Đảm bảo đúng thị trường tiêu thụ.
    * Đảm bảo đúng quy định xuất khẩu.
    * Ngăn ngừa thu hồi sản phẩm.
    * Ngăn ngừa từ chối nhập khẩu.

    ==================================================
    2. PHẠM VI ÁP DỤNG
    ==================================================

    Áp dụng cho:

    □ Mì gói

    □ Mì ly

    □ Mì tô

    □ Phở

    □ Bún

    □ Hủ tiếu

    □ Gia vị

    □ Bao bì nội địa

    □ Bao bì xuất khẩu

    ==================================================
    3. THUẬT NGỮ
    ==================================================

    Regulatory Compliance

    Tuân thủ pháp lý.

    ---

    Mandatory Information

    Thông tin bắt buộc phải thể hiện.

    ---

    Market

    Thị trường mục tiêu.

    Ví dụ:

    * Việt Nam
    * Campuchia
    * Hoa Kỳ
    * EU
    * Nga

    ---

    Export Compliance

    Tuân thủ quy định xuất khẩu.

    ==================================================
    4. NGUYÊN TẮC KIỂM TRA
    ==================================================

    Không được tự suy diễn luật.

    Không được sử dụng trí nhớ AI làm căn cứ pháp lý.

    Bắt buộc đối chiếu:

    03.5_DM_QuyDinhQuocGia.xlsx

    Nếu không tìm thấy quy định:

    NOT_VERIFIED

    ==================================================
    5. XÁC ĐỊNH THỊ TRƯỜNG
    ==================================================

    Bước 1

    Xác định thị trường mục tiêu.

    Ví dụ:

    VN

    KH

    USA

    EU

    RU

    ---

    Bước 2

    Tải bộ quy định tương ứng.

    ---

    Bước 3

    Thực hiện kiểm tra.

    Nếu không xác định được thị trường:

    MARKET_NOT_DEFINED

    ==================================================
    6. KIỂM TRA THÔNG TIN BẮT BUỘC
    ==================================================

    Kiểm tra:

    □ Tên sản phẩm

    □ Thành phần

    □ Khối lượng tịnh

    □ Hướng dẫn sử dụng

    □ Điều kiện bảo quản

    □ Nhà sản xuất

    □ Xuất xứ

    □ NSX

    □ HSD

    □ Cảnh báo dị ứng

    Đối chiếu:

    Mandatory_Fields

    ==================================================
    7. KIỂM TRA THÀNH PHẦN
    ==================================================

    Đánh giá:

    □ Có khai báo đầy đủ

    □ Đúng định dạng

    □ Đúng ngôn ngữ

    □ Đúng thị trường

    Nếu thiếu:

    INGREDIENT_REGULATORY_ERROR

    ==================================================
    8. KIỂM TRA DỊ ỨNG
    ==================================================

    Đánh giá:

    □ Có khai báo

    □ Đúng nhóm dị ứng

    □ Đúng thị trường

    Nếu thiếu:

    ALLERGEN_REGULATORY_ERROR

    ==================================================
    9. KIỂM TRA DINH DƯỠNG
    ==================================================

    Đánh giá:

    □ Có yêu cầu bảng dinh dưỡng hay không

    □ Đúng định dạng

    □ Đúng đơn vị

    □ Đúng ngôn ngữ

    Nếu không phù hợp:

    NUTRITION_REGULATORY_ERROR

    ==================================================
    10. KIỂM TRA NGÔN NGỮ BẮT BUỘC
    ==================================================

    Đối chiếu:

    Market_Language

    Ví dụ:

    Campuchia

    ↓

    Yêu cầu tiếng Khmer theo quy định nội bộ/thị trường mục tiêu.

    ---

    Nga

    ↓

    Yêu cầu tiếng Nga.

    ---

    Nếu thiếu:

    MANDATORY_LANGUAGE_MISSING

    ==================================================
    11. KIỂM TRA XUẤT XỨ
    ==================================================

    Đánh giá:

    □ Có khai báo xuất xứ

    □ Đúng ngôn ngữ

    □ Đúng định dạng

    Ví dụ:

    Made in Vietnam

    Nếu sai:

    ORIGIN_ERROR

    ==================================================
    12. KIỂM TRA BARCODE PHÁP LÝ
    ==================================================

    Kiểm tra:

    □ GTIN

    □ EAN13

    □ ITF14

    □ GS1

    Nếu không phù hợp:

    BARCODE_REGULATORY_ERROR

    ==================================================
    13. KIỂM TRA BIỂU TƯỢNG
    ==================================================

    Kiểm tra:

    □ Tái chế

    □ Thực phẩm

    □ Vận chuyển

    □ Ký hiệu bắt buộc khác

    Nếu sai:

    SYMBOL_COMPLIANCE_ERROR

    ==================================================
    14. KIỂM TRA THEO THỊ TRƯỜNG
    ==================================================

    VIỆT NAM

    Đối chiếu:

    Vietnam_Rules

    ---

    CAMPUCHIA

    Đối chiếu:

    Cambodia_Rules

    ---

    HOA KỲ

    Đối chiếu:

    USA_FDA_Rules

    ---

    EU

    Đối chiếu:

    EU_Rules

    ---

    NGA

    Đối chiếu:

    Russia_Rules

    ==================================================
    15. ĐỐI CHIẾU LỖI PHÁP LÝ LỊCH SỬ
    ==================================================

    Đối chiếu:

    Historical_Regulatory_Error

    Kiểm tra:

    □ Thiếu dị ứng

    □ Sai tên sản phẩm

    □ Sai xuất xứ

    □ Sai thành phần

    Nếu phát hiện:

    REPEATED_REGULATORY_ERROR

    ==================================================
    16. ĐÁNH GIÁ MỨC ĐỘ RỦI RO
    ==================================================

    CRITICAL

    □ Thiếu thông tin bắt buộc

    □ Sai thành phần

    □ Sai dị ứng

    □ Sai xuất xứ

    □ Sai thị trường

    □ Vi phạm quy định pháp lý

    ---

    MAJOR

    □ Sai định dạng

    □ Thiếu ngôn ngữ bắt buộc

    □ Sai biểu tượng

    ---

    MINOR

    □ Trình bày chưa tối ưu

    ==================================================
    17. ĐIỀU KIỆN KHÓA PHÁT HÀNH
    ==================================================

    Nếu tồn tại:

    REGULATORY_ERROR

    ↓

    REJECT_FOR_PRODUCTION

    ==================================================
    18. KẾT QUẢ ĐẦU RA
    ==================================================

    AI phải xuất:

    1. Thị trường đánh giá

    ---

    2. Quy định áp dụng

    ---

    3. Danh sách lỗi pháp lý

    ---

    4. Mức độ rủi ro

    ---

    5. Hành động khắc phục

    ---

    6. Kết luận

    PASS

    hoặc

    FAIL

# 02.9_Engine_LoiLichSu.md

    Mã tài liệu: MILIKET-HIS-001

    Phiên bản: V2.0 Learning Engine

    ==================================================

    1. MỤC ĐÍCH
    ==================================================

    Ngăn chặn việc tái diễn các lỗi artwork đã từng xảy ra.

    Mục tiêu:

    * Không để doanh nghiệp lặp lại lỗi cũ.
    * Tích lũy tri thức doanh nghiệp.
    * Chuyển lỗi thực tế thành bài học kinh nghiệm.
    * Tự động đề xuất CAPA mới.
    * Tự động đề xuất cập nhật thư viện tri thức.

    ==================================================
    2. NGUYÊN TẮC CỐT LÕI
    =====================

    Mọi lỗi đã từng xảy ra phải được xem là tài sản tri thức.

    AI phải kiểm tra:

    Không chỉ:

    "Artwork có đúng hay không"

    Mà còn:

    "Artwork có giống lỗi đã từng xảy ra hay không"

    Và:

    "Lỗi này có tạo ra tri thức mới hay không"

    ==================================================
    3. NGUỒN DỮ LIỆU
    ================

    Bắt buộc đối chiếu:

    04.1_ThuVien_LoiLichSu.xlsx

    04.2_ThuVien_BaiHocKinhNghiem.xlsx

    04.3_ThuVien_CAPA.xlsx

    04.4_HangCho_CapNhat_AI.xlsx

    ---

    Nguồn dữ liệu:

    □ Audit nội bộ

    □ Khiếu nại khách hàng

    □ CAPA

    □ Nhà in

    □ Regulatory

    □ Xuất khẩu

    □ Kho vận

    □ Marketing

    ==================================================
    4. QUY TRÌNH KIỂM TRA
    =====================

    Bước 1

    Audit artwork.

    ↓

    Bước 2

    Xác định lỗi hiện tại.

    ↓

    Bước 3

    So sánh với thư viện lỗi lịch sử.

    ↓

    Bước 4

    Đánh giá mức độ tương đồng.

    ↓

    Bước 5

    Đánh giá nguy cơ tái diễn.

    ↓

    Bước 6

    Đề xuất CAPA.

    ↓

    Bước 7

    Kiểm tra lỗi đã tồn tại trong thư viện hay chưa.

    ↓

    Bước 8

    Nếu chưa tồn tại:

    Tạo đề xuất học tập AI.

    ↓

    Bước 9

    Ghi vào:

    04.4_HangCho_CapNhat_AI.xlsx

    Trạng thái:

    Pending

    ==================================================
    5. NHÓM LỖI LỊCH SỬ
    ===================

    NHÓM 01

    THÀNH PHẦN

    □ Thiếu thành phần

    □ Sai thành phần

    □ Sai thứ tự thành phần

    ---

    NHÓM 02

    PHỤ GIA

    □ Sai INS

    □ Sai tên INS

    □ Sai chức năng INS

    ---

    NHÓM 03

    DỊ ỨNG

    □ Thiếu dị ứng

    □ Sai dị ứng

    ---

    NHÓM 04

    DỊCH THUẬT

    □ Sai tiếng Anh

    □ Sai Khmer

    □ Sai tiếng Nga

    □ Dịch máy

    ---

    NHÓM 05

    BARCODE

    □ Barcode sát mép cắt

    □ Barcode vùng hàn

    □ Barcode không quét được

    □ GTIN sai

    ---

    NHÓM 06

    BAO BÌ

    □ HSD nằm vùng seal

    □ Chữ bị dao cắt

    □ Reverse text quá nhỏ

    □ Font quá nhỏ

    ---

    NHÓM 07

    PHÁP LÝ

    □ Thiếu nội dung bắt buộc

    □ Sai xuất xứ

    □ Sai thị trường

    ---

    NHÓM 08

    SAP

    □ Sai SKU

    □ Sai Product Family

    □ Sai GTIN

    □ Sai BOM

    ==================================================
    6. PHƯƠNG PHÁP ĐỐI CHIẾU
    ========================

    Kiểm tra:

    □ Loại lỗi

    □ Nguyên nhân

    □ Vị trí lỗi

    □ Tác động

    □ Hành động khắc phục

    Nếu trùng:

    REPEATED_HISTORICAL_ERROR

    ==================================================
    7. ĐÁNH GIÁ MỨC ĐỘ TƯƠNG ĐỒNG
    =============================

    EXACT_MATCH

    Trùng hoàn toàn.

    ---

    HIGH_SIMILARITY

    Giống trên 80%.

    ---

    MEDIUM_SIMILARITY

    Giống từ 50–80%.

    ---

    LOW_SIMILARITY

    Giống dưới 50%.

    ==================================================
    8. CỜ CẢNH BÁO
    ==============

    REPEATED_HISTORICAL_ERROR

    ---

    CRITICAL_HISTORICAL_MATCH

    ---

    CAPA_NOT_EFFECTIVE

    ---

    LESSON_NOT_APPLIED

    ==================================================
    8A. AI LEARNING PROPOSAL
    ========================

    Nếu phát hiện:

    □ Lỗi mới

    □ CAPA mới

    □ Root Cause mới

    □ Bài học kinh nghiệm mới

    □ Mẫu lỗi mới

    AI phải tạo đề xuất học tập.

    Không được cập nhật trực tiếp:

    04.1_ThuVien_LoiLichSu.xlsx

    04.2_ThuVien_BaiHocKinhNghiem.xlsx

    04.3_ThuVien_CAPA.xlsx

    ---

    AI chỉ được ghi vào:

    04.4_HangCho_CapNhat_AI.xlsx

    ---

    Sheet:

    Pending_Historical_Error

    Pending_Lessons_Learned

    Pending_CAPA

    ---

    Trạng thái:

    Pending

    ==================================================
    9. ĐÁNH GIÁ RỦI RO
    ==================

    CRITICAL

    □ Thu hồi sản phẩm

    □ Từ chối xuất khẩu

    □ Barcode không quét được

    □ Sai thành phần

    □ Sai dị ứng

    ---

    MAJOR

    □ In lại bao bì

    □ Hủy vật tư

    □ Chậm giao hàng

    ---

    MINOR

    □ Ảnh hưởng hình ảnh thương hiệu

    ==================================================
    10. QUY TẮC ĐẶC BIỆT CHO MILIKET
    ================================

    Luôn kiểm tra:

    □ Barcode sát mép cắt

    □ Barcode vùng hàn

    □ HSD vùng seal

    □ Sai Khmer

    □ Sai tiếng Anh

    □ Sai INS

    □ Sai thành phần

    □ Sai Product Name

    □ Sai GTIN

    □ Sai dữ liệu SAP

    ==================================================
    11. LIÊN KẾT BÀI HỌC KINH NGHIỆM
    ================================

    Đối chiếu:

    04.2_ThuVien_BaiHocKinhNghiem.xlsx

    Ví dụ:

    LL001

    Barcode cách dao cắt tối thiểu 15 mm.

    ↓

    Nếu barcode < 15 mm

    ↓

    LESSON_NOT_APPLIED

    ==================================================
    12. LIÊN KẾT CAPA
    =================

    Đối chiếu:

    04.3_ThuVien_CAPA.xlsx

    Kiểm tra:

    □ CAPA đã thực hiện

    □ CAPA hiệu quả

    □ CAPA không hiệu quả

    ==================================================
    12A. KIỂM TRA TRI THỨC MỚI
    ==========================

    AI phải đánh giá:

    Lỗi hiện tại có tạo ra tri thức mới hay không.

    ---

    Ví dụ:

    Lỗi QR Code sát mép cắt lần đầu xuất hiện.

    ↓

    Đề xuất Lesson mới.

    ---

    Ví dụ:

    Lỗi Khmer mới.

    ↓

    Đề xuất Historical Error mới.

    ---

    Ví dụ:

    Root Cause mới.

    ↓

    Đề xuất CAPA mới.

    ==================================================
    13. ĐIỀU KIỆN KHÓA PHÁT HÀNH
    ============================

    Nếu phát hiện:

    CRITICAL_HISTORICAL_MATCH

    ↓

    REJECT_FOR_PRODUCTION

    ==================================================
    14. KẾT QUẢ ĐẦU RA
    ==================

    AI phải xuất:

    1. Lỗi hiện tại

    2. Lỗi lịch sử tương ứng

    3. Mức độ tương đồng

    4. Nguyên nhân gốc

    5. CAPA liên quan

    6. Bài học kinh nghiệm liên quan

    7. Mức độ rủi ro

    8. Kết luận PASS / FAIL

    ---

    AI Learning Required:

    YES / NO

    ---

    Nếu YES:

    Proposal Type

    Proposal ID

    Target Sheet

    Status

    ---

    Ví dụ:

    Proposal Type:
    Historical Error

    Target Sheet:
    Pending_Historical_Error

    Status:
    Pending

    ==================================================
    15. QUY TẮC PHÊ DUYỆT
    =====================

    AI được phép:

    □ Đề xuất

    □ Ghi vào hàng chờ

    AI không được phép:

    □ Tự duyệt

    □ Tự cập nhật thư viện chính

    □ Tự xóa dữ liệu lịch sử

    Mọi cập nhật chính thức phải được QA hoặc Packaging phê duyệt.

# 02.10_Engine_PhatHanh.md

    Mã tài liệu: MILIKET-RELEASE-001

    Phiên bản: V2.0 Release Governance Engine

    ==================================================

    1. MỤC ĐÍCH
    ==================================================

    Đưa ra quyết định phát hành cuối cùng cho artwork.

    Mục tiêu:

    □ Chỉ phát hành artwork đạt yêu cầu

    □ Ngăn artwork lỗi đi vào sản xuất

    □ Ngăn artwork lỗi đi vào xuất khẩu

    □ Đảm bảo mọi lỗi Critical được xử lý

    □ Đảm bảo tri thức mới được ghi nhận

    □ Đảm bảo CAPA được theo dõi

    ==================================================
    2. VAI TRÒ
    ==========

    Engine này không trực tiếp kiểm tra:

    □ Thành phần

    □ INS

    □ Dị ứng

    □ Barcode

    □ Dịch thuật

    □ Pháp lý

    Engine này chỉ:

    Thu thập kết quả từ các Engine

    ↓

    Tổng hợp

    ↓

    Đánh giá rủi ro

    ↓

    Đánh giá tri thức mới

    ↓

    Ra quyết định phát hành cuối cùng

    ==================================================
    3. NGUỒN DỮ LIỆU ĐẦU VÀO
    ========================

    Bắt buộc nhận kết quả từ:

    □ 02.1_Engine_SanPham

    □ 02.2_Engine_ThanhPhan

    □ 02.3_Engine_PhuGia_INS

    □ 02.4_Engine_DiUng

    □ 02.5_Engine_DichThuat

    □ 02.6_Engine_GS1_Barcode

    □ 02.7_Engine_BaoBi_InAn

    □ 02.8_Engine_PhapLy

    □ 02.9_Engine_LoiLichSu

    ---

    Bắt buộc đối chiếu:

    03.1_DM_SanPham.xlsx

    04.1_ThuVien_LoiLichSu.xlsx

    04.2_ThuVien_BaiHocKinhNghiem.xlsx

    04.3_ThuVien_CAPA.xlsx

    04.4_HangCho_CapNhat_AI.xlsx

    ==================================================
    4. QUY TRÌNH TỔNG HỢP
    =====================

    Bước 1

    Thu thập toàn bộ kết quả audit.

    ↓

    Bước 2

    Phân loại lỗi:

    □ Critical

    □ Major

    □ Minor

    □ Info

    ↓

    Bước 3

    Kiểm tra Historical Error.

    ↓

    Bước 4

    Kiểm tra Learning Proposal.

    ↓

    Bước 5

    Kiểm tra Pending Update.

    ↓

    Bước 6

    Áp dụng Release Gate.

    ↓

    Bước 7

    Ra quyết định cuối cùng.

    ==================================================
    5. QUY TẮC AUTO REJECT
    ======================

    Nếu tồn tại ít nhất một lỗi:

    Critical

    ↓

    REJECT_FOR_PRODUCTION

    ---

    Ví dụ:

    □ Sai thành phần

    □ Sai dị ứng

    □ Sai INS

    □ Sai GTIN

    □ Sai Product Name

    □ Sai Net Weight

    □ Sai dữ liệu SAP

    □ Sai Barcode

    □ Sai pháp lý

    □ Barcode không quét được

    □ Sai thị trường

    ==================================================
    6. QUY TẮC HOLD FOR REVIEW
    ==========================

    Nếu:

    Không có Critical

    Nhưng có Major

    ↓

    HOLD_FOR_REVIEW

    ---

    Ví dụ:

    □ Sai dịch thuật

    □ Sai Khmer

    □ Barcode sát mép cắt

    □ Font quá nhỏ

    □ HSD sát vùng hàn

    □ Reverse Text Risk

    ==================================================
    7. QUY TẮC APPROVED AFTER CORRECTION
    ====================================

    Nếu:

    Không có Critical

    Không có Major

    Có Minor

    ↓

    APPROVED_AFTER_CORRECTION

    ==================================================
    8. QUY TẮC APPROVED FOR MASS PRODUCTION
    =======================================

    Nếu:

    Không có Critical

    Không có Major

    Không có Minor

    Hoặc chỉ có Info

    ↓

    APPROVED_FOR_MASS_PRODUCTION

    ==================================================
    9. KIỂM TRA PHÊ DUYỆT
    =====================

    Đối chiếu:

    Approval_Master

    Kiểm tra:

    □ Marketing

    □ QA

    □ R&D

    □ Regulatory

    □ Packaging

    Nếu thiếu:

    APPROVAL_MISSING

    ↓

    HOLD_FOR_REVIEW

    ==================================================
    10. KIỂM TRA CAPA
    =================

    Đối chiếu:

    04.3_ThuVien_CAPA.xlsx

    Nếu:

    CAPA_NOT_CLOSED

    ↓

    HOLD_FOR_REVIEW

    ---

    Nếu:

    CAPA_NOT_EFFECTIVE

    ↓

    HOLD_FOR_REVIEW

    ==================================================
    10A. KIỂM TRA AI LEARNING
    =========================

    Kiểm tra:

    AI Learning Required

    ---

    Nếu YES

    ↓

    Tạo Proposal

    ---

    Ghi vào:

    04.4_HangCho_CapNhat_AI.xlsx

    ---

    Sheet:

    □ Pending_Historical_Error

    □ Pending_Lessons_Learned

    □ Pending_CAPA

    ---

    Status:

    Pending

    ==================================================
    11. KIỂM TRA LỖI LỊCH SỬ
    ========================

    Nếu:

    CRITICAL_HISTORICAL_MATCH

    ↓

    REJECT_FOR_PRODUCTION

    ---

    Nếu:

    LESSON_NOT_APPLIED

    ↓

    HOLD_FOR_REVIEW

    ==================================================
    11A. KIỂM TRA PROPOSAL ĐANG CHỜ DUYỆT
    =====================================

    Nếu tồn tại Proposal Pending:

    Không được tự động cập nhật:

    □ 04.1_ThuVien_LoiLichSu.xlsx

    □ 04.2_ThuVien_BaiHocKinhNghiem.xlsx

    □ 04.3_ThuVien_CAPA.xlsx

    ---

    Trạng thái:

    KNOWLEDGE_UPDATE_PENDING

    ==================================================
    12. KIỂM TRA SAP
    ================

    Đối chiếu:

    03.1_DM_SanPham.xlsx

    Kiểm tra:

    □ SKU

    □ GTIN

    □ Product Family

    □ ItemCode

    Nếu sai:

    SAP_MISMATCH

    ↓

    REJECT_FOR_PRODUCTION

    ==================================================
    13. KIỂM TRA BARCODE
    ====================

    Nếu:

    BARCODE_ERROR

    ↓

    REJECT_FOR_PRODUCTION

    ---

    Nếu:

    BARCODE_SCAN_RISK

    ↓

    HOLD_FOR_REVIEW

    ==================================================
    14. KIỂM TRA PHÁP LÝ
    ====================

    Nếu:

    REGULATORY_ERROR

    ↓

    REJECT_FOR_PRODUCTION

    ==================================================
    15. MA TRẬN QUYẾT ĐỊNH
    ======================

    Critical

    ↓

    REJECT_FOR_PRODUCTION

    ---

    Major

    ↓

    HOLD_FOR_REVIEW

    ---

    Minor

    ↓

    APPROVED_AFTER_CORRECTION

    ---

    Info

    ↓

    APPROVED_FOR_MASS_PRODUCTION

    ==================================================
    15A. MA TRẬN TRI THỨC
    =====================

    Lỗi mới

    ↓

    Historical Proposal

    ---

    CAPA mới

    ↓

    CAPA Proposal

    ---

    Root Cause mới

    ↓

    CAPA Proposal

    ---

    Bài học mới

    ↓

    Lesson Proposal

    ==================================================
    16. ĐẦU RA BẮT BUỘC
    ===================

    AI phải xuất:

    1. Tổng số lỗi Critical

    2. Tổng số lỗi Major

    3. Tổng số lỗi Minor

    4. Tổng số lỗi Info

    5. Danh sách lỗi khóa phát hành

    6. CAPA yêu cầu

    7. Trạng thái phát hành

    8. AI Learning Required

    9. Proposal Created

    10. Target Sheet

    11. Pending Status

    ==================================================
    17. KẾT QUẢ CUỐI CÙNG
    =====================

    Chỉ được trả về một:

    APPROVED_FOR_MASS_PRODUCTION

    ---

    APPROVED_AFTER_CORRECTION

    ---

    HOLD_FOR_REVIEW

    ---

    REJECT_FOR_PRODUCTION

    ---

    Knowledge Status:

    NO_UPDATE_REQUIRED

    hoặc

    PENDING_APPROVAL

    ==================================================
    18. QUY TẮC ĐẶC BIỆT CHO MILIKET
    ================================

    Các lỗi sau luôn:

    REJECT_FOR_PRODUCTION

    □ Sai thành phần

    □ Sai dị ứng

    □ Sai INS

    □ Sai GTIN

    □ Sai Product Name

    □ Sai Net Weight

    □ Sai dữ liệu SAP

    □ Sai Barcode

    □ Sai pháp lý

    □ Tái diễn lỗi Critical

    ==================================================
    19. NHẬT KÝ PHÁT HÀNH
    =====================

    Mỗi lần audit phải ghi:

    □ Ngày giờ

    □ SKU

    □ Product Name

    □ Artwork Version

    □ Người yêu cầu

    □ Kết quả

    □ Lý do

    □ Danh sách lỗi

    □ Proposal ID

    □ Knowledge Status

    ==================================================
    20. AI LEARNING GOVERNANCE
    ==========================

    AI được phép:

    □ Đề xuất lỗi mới

    □ Đề xuất CAPA mới

    □ Đề xuất bài học mới

    □ Ghi vào 04.4_HangCho_CapNhat_AI.xlsx

    ---

    AI không được phép:

    □ Tự duyệt

    □ Tự cập nhật thư viện chính

    □ Tự xóa dữ liệu

    □ Tự sửa CAPA đã phê duyệt

    ---

    Mọi cập nhật chính thức phải được:

    QA

    hoặc

    Packaging

    hoặc

    Regulatory

    phê duyệt.