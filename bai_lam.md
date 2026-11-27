# BÀI LÀM – ĐÁNH GIÁ NĂNG LỰC FRONTEND (K24)

- **Mã đề:** 01
- **Họ tên:** Nguyễn Quang Huy
- **Lớp:** KS24-CNTT2
- **Link repository:** https://github.com/HuyQuang2601/KS24-CNTT2-NguyenQuangHuy_Frontend_OnTapDanhGiaNangLuc
- **Hệ điều hành (Windows/macOS):** Windows
- **Mã commit P2 đã nộp trước phút 90 (gõ `git log --oneline -1`):** `ee85c2a`
- **Phiên bản Node.js (gõ `node -v`):** `v24.22.1`

## 4.1. Giao diện danh sách sản phẩm

> Pha 1 – mức AI-0 (không dùng AI).

> Chấm trực tiếp trên mã nguồn thư mục officemart_admin. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [x] 4.1.1. Bố cục trang
- [x] 4.1.2. Bảng sản phẩm
- [x] 4.1.3. Định dạng dữ liệu
- [x] 4.1.4. Hiển thị trên điện thoại

## 4.2. Thêm, sửa, xoá sản phẩm qua API

> Pha 1 – mức AI-0 (không dùng AI).

> Chấm trực tiếp trên mã nguồn thư mục officemart_admin.

- [x] 4.2.1. Tải danh sách
- [x] 4.2.2. Form thêm sản phẩm
- [x] 4.2.3. Gửi form
- [x] 4.2.4. Sửa sản phẩm
- [x] 4.2.5. Xoá sản phẩm

## 4.3. Tìm kiếm, lọc và phân trang

> Pha 2 – mức AI-2 (được dùng AI, ghi nhật ký ở Mục 4.3.5).

> Mục 4.3.1 đến 4.3.3 và ý c của Mục 4.3.4 chấm trực tiếp trên mã nguồn.

- [x] 4.3.1. Tìm kiếm và lọc
- [x] 4.3.2. Phân trang
- [x] 4.3.3. Đồng bộ URL

### 4.3.4. Phản biện mã do AI sinh

#### a) Thao tác làm danh sách hiển thị sai

Các bước thao tác:

```text
1. Mở hai cửa sổ terminal trong thư mục officemart_admin, chạy `npm run api:cham` và `npm run dev`.
2. Mở trình duyệt tại http://localhost:5173/products và mở DevTools (F12) -> tab Network.
3. Gõ `ban` vào ô tìm kiếm và chờ khoảng 400 ms để request `GET /api/products?q=ban...` được gửi đi (trong chế độ `api:cham`, request này mất 2,5 giây mới trả về).
4. Ngay trong lúc request `q=ban` đang chờ (pending), xóa và nhập ngay `chuot` vào ô tìm kiếm, chờ 400 ms để request `GET /api/products?q=chuot...` được gửi đi (request này chỉ mất 0,1 giây).
```

Kết quả hiển thị:

```text
Sau khi request `q=chuot` hoàn thành trước (0,1 giây), danh sách hiển thị đúng các sản phẩm chứa `chuot`. Tuy nhiên đến khoảng giây thứ 2,5, request `q=ban` mới trả về và ghi đè lại danh sách trên màn hình bằng kết quả của `ban`, trong khi ô tìm kiếm và URL vẫn đang là `chuot`.
```

Kết quả đúng:

```text
Danh sách phải luôn hiển thị kết quả tương ứng với từ khóa mới nhất là `chuot`, không bị kết quả trả về muộn của `ban` ghi đè.
```

#### b) Vì sao hook hiển thị sai

Trong `officemart_admin/src/ai/useProductSearch_ai.js`, `useEffect` gọi `api.get('/products', { params })` nhưng không hủy request cũ bằng `AbortController` khi `params` thay đổi. Khi request trước (`q=ban`) có độ trễ lớn hơn và hoàn thành sau request mới (`q=chuot`), nó vẫn thực thi `setData(res.data.data)`, `setTotal(res.data.total)` và `setLoading(false)`, làm ghi đè kết quả mới nhất bằng dữ liệu cũ.

#### c) Hook đã sửa

> Chấm trực tiếp trên file src/hooks/useProductSearch.js và trang danh sách.

Đã cài đặt tại `officemart_admin/src/hooks/useProductSearch.js` và sử dụng trong `ProductListPage` (`officemart_admin/src/App.jsx`): mỗi lần `params.q`, `params.category`, `params.status`, `params.page`, `params.limit` hoặc `version` đổi, hook tạo một `AbortController` mới, truyền `signal: controller.signal` vào `api.get('/products', ...)` và gọi `controller.abort()` trong hàm cleanup của `useEffect`; đồng thời bỏ qua lỗi hủy bằng `axios.isCancel(err)` và chỉ tắt `loading` khi `!controller.signal.aborted`.

### 4.3.5. Nhật ký dùng AI (giữ – sửa – loại bỏ)

> Ghi ít nhất 2 lần dùng AI có ảnh hưởng đến mã nộp. Không dùng AI trong Pha 2 thì xoá bảng và ghi "Không sử dụng AI trong Pha 2".

| Lần | Câu lệnh chính gửi cho AI | Đoạn mã hoặc ý AI đưa ra (file) | Quyết định (giữ/sửa/loại bỏ) | Lý do | Bằng chứng kiểm chứng (chạy thử gì, kết quả) |
|---|---|---|---|---|---|
| 1 | Hỗ trợ cài đặt tìm kiếm debounce 400 ms, lọc danh mục/trạng thái, phân trang và đồng bộ URL bằng `useSearchParams` cho trang danh sách sản phẩm | `officemart_admin/src/App.jsx` (`ProductListPage`) | Sửa | Giữ luồng `useSearchParams` và `setTimeout` 400 ms, nhưng chỉnh lại để `trim()` từ khóa trước khi gọi API, đưa `page` về `1` khi đổi bộ lọc, và xử lý `page < 1` hoặc `page > totalPages` cùng đầy đủ `data-testid` (`search-input`, `category-filter`, `status-filter`, `pagination`, `page-prev`, `page-next`, `page-current`) | Chạy `npm run tu-kiem-tra` đạt 3/3 test; chạy `npm exec vite -- build` thành công (89 modules); kiểm tra URL query và phân trang trên trang `/products` |
| 2 | Sửa custom hook tìm kiếm `useProductSearch` để tránh hiển thị kết quả cũ khi API trả về chậm không theo thứ tự | `officemart_admin/src/hooks/useProductSearch.js` | Giữ có chỉnh sửa | Giữ cơ chế `AbortController` + `axios.isCancel(err)` trong `useEffect`, bổ sung state `version` + hàm `reload` cho nút `retry-button` và kiểm tra `!controller.signal.aborted` trước khi `setLoading(false)` | Chạy `npm exec vite -- build` thành công; kiểm tra với `npm run api:cham` khi đổi nhanh từ `ban` sang `chuot` thì request cũ bị hủy trên Network và danh sách luôn giữ đúng kết quả `chuot` |

## Ghi chú (không tính điểm)

- **Từ khóa chỉ có khoảng trắng:** `ProductListPage` truyền `debouncedQ.trim()` vào `useProductSearch` (`officemart_admin/src/App.jsx`), nên chuỗi toàn khoảng trắng được xử lý như từ khóa rỗng (`""`).
- **Số trang trên URL không hợp lệ (`page=-3`, `page=0`, `page=abc`):** Kiểm tra `Number.isInteger(n) && n > 0 ? n : 1` để đưa mọi giá trị không hợp lệ về trang `1`.
- **Số trang vượt quá tổng số trang (`page=999`):** `useEffect` kiểm tra `!loading && total > 0 && page > totalPages` và gọi `updateQuery({ page: totalPages })` để chuyển về trang cuối cùng.
- **Đổi từ khóa hoặc bộ lọc khi đang ở trang sau:** `onChange` của ô tìm kiếm, lọc danh mục và lọc trạng thái đều gọi `updateQuery({ ..., page: 1 })` để quay về trang `1`.
- **Kiểm tra đã chạy trên mã nguồn hiện tại:**
  - `npm run tu-kiem-tra`: 3/3 bài kiểm tra đạt.
  - `npm exec vite -- build`: build production thành công.
