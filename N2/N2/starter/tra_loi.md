# Trả lời
## (1) Chiều cao phần đầu trang `.site-header`

- **390 px:** 168 px
- **768 px:** 113.6 px
- **1024 px:** 72 px
- **1280 px:** 72 px

## (2) Bề rộng nhỏ nhất để 3 khối nằm gọn một hàng

- **Bề rộng nhỏ nhất:** khoảng **960–1024 px**.
- **Vì sao khác 768 px:** ở `768 px`, `.site-header` đã xếp hàng và cho phép xuống dòng `flex-wrap: wrap`, nhưng tổng bề rộng tối thiểu của `.site-name`, `.search-form` và `.site-nav` lớn hơn `768 - 32 = 736 px` khả dụng nên `.site-nav` buộc phải rớt xuống hàng dưới.