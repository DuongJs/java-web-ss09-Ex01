# Phan tich loi gio hang

## Van de

Gio hang bi mat du lieu sau khi nguoi dung them san pham va duoc chuyen huong sang trang thanh toan.

## Nguyen nhan

- Du lieu gio hang truoc do duoc dat trong `HttpServletRequest`.
- `request` chi ton tai trong mot vong doi request-response duy nhat.
- Sau khi `redirect` tu `/add-to-cart` sang `/checkout`, trinh duyet tao ra request moi.
- Request moi khong giu lai du lieu da luu o request cu, nen gio hang tro ve rong.

## Ket luan

Van de nam o pham vi luu tru du lieu, khong nam o ban than thao tac `redirect`.

## Cach xu ly phu hop

Can luu gio hang vao `HttpSession` de du lieu ton tai qua nhieu request cua cung mot nguoi dung.