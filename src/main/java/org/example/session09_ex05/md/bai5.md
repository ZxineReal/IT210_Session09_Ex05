## Luồng:
~~~
Client → ?lang=ja  → LocaleChangeInterceptor (chặn request)
                       ↓
                LocaleResolver.resolveLocale()
                       ↓
                MessageSource.getMessage(code, locale)
                       ↓
                Thymeleaf render #{...} theo locale
~~~

## Công cụ đánh chặn URL:
- LocaleChangeInterceptor – Đây là Interceptor của Spring MVC, tự động kiểm tra tham số ?lang=xx và thay đổi locale hiện tại.
### Lựa chọn LocaleResolver:
- CookieLocaleResolver (khuyến nghị)
- Lý do chọn CookieLocaleResolver:

### Yêu cầu số 2 của Sếp: “Hôm sau họ vào lại, web vẫn phải tự biết họ thích tiếng Nhật”.
- Cookie tồn tại lâu (có thể set maxAge), ngay cả khi đóng trình duyệt hay tắt máy.
- SessionLocaleResolver chỉ sống trong 1 session → không đáp ứng yêu cầu.