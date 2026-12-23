---
status: open
type: task
priority: 2
parent:
deps: []
owner:
---

# [Client] Tối ưu giao diện thao tác và phím tắt

## Bối cảnh

HUD hiện tại của client đã bám sát bố cục gốc, nhưng một số thao tác điều khiển, phím tắt và lưu trạng thái theo nhân vật vẫn còn bất tiện khi chơi liên tục:

- Giữ chuột trái để chạy bị khựng/chặn khi con trỏ đi ngang qua các cửa sổ thụ động (khung chat, bảng chỉ số, nhiệm vụ...).
- Ô vật phẩm nhanh `1–9` cần hỗ trợ thao tác linh hoạt hơn (click trái nhấc/đặt dính chuột bên cạnh kéo thả, chuột phải/`Esc` để hủy) và đồng bộ icon đúng theo `quick_slots`.
- Khi cưỡi ngựa (`horse == true`), tên nhân vật và thanh máu trên đầu có thể che phần đầu/mặt nhân vật nếu chưa nâng offset Y.
- Các trạng thái thao tác theo nhân vật (chiêu trái/phải, chạy/đi bộ, cưỡi ngựa, chế độ PK, ô nhanh `1–9`) chưa được lưu riêng theo nhân vật để tự khôi phục khi đăng nhập lại.
- Chưa có cơ chế xác nhận nhanh (`Enter`/`Esc`) khi vứt vật phẩm quý (Hoàng Kim hoặc nhiều dòng ma pháp) và tùy chọn phím tắt/QoL gọn nhẹ không làm thay đổi bố cục HUD.

## Việc cần làm

Giữ nguyên bố cục HUD hiện có, bổ sung các cải tiến QoL ở `bins/client/src/`:

1. **Chạy xuyên cửa sổ thụ động (`ui_manager.rs`, `main.rs`):**
   - Cho phép giữ chuột trái di chuyển (`hold-to-walk`) không bị chặn khi con trỏ đang lướt qua các bề mặt thụ động (như khung chat, bảng thông tin, nhiệm vụ), chỉ chặn click bắt đầu tương tác UI khi `just_pressed`.
2. **Thao tác ô vật phẩm nhanh `1–9` (`hud_ui.rs`, `inv_ui.rs`, `main.rs`):**
   - Hỗ trợ cả **click trái dính chuột** (click để nhấc/đặt vào ô nhanh) lẫn kéo thả; nhấn chuột phải hoặc `Esc` để hủy vật phẩm đang giữ.
   - Đảm bảo icon hiển thị trên ô nhanh tra cứu từ dữ liệu vật phẩm (`quick_slots` / `PotionCatalog`), không hardcode đường dẫn `.spr`.
3. **Nâng độ cao tên & thanh máu khi cưỡi ngựa (`main.rs`):**
   - Khi `horse == true` (ở cả nhân vật chính và người chơi khác), cộng thêm offset Y phù hợp cho overhead name và HP bar để không che mặt nhân vật.
4. **Lưu và khôi phục cấu hình thao tác theo nhân vật (`main.rs` / `options.rs`):**
   - Lưu runtime state theo nhân vật (chiêu trái/phải, chạy/đi bộ, cưỡi ngựa, chế độ PK, ô nhanh `1–9`) vào file cấu hình runtime (nằm trong `.gitignore`, không commit) và tự khôi phục khi vào game.
5. **Xác nhận vứt vật phẩm quý (`inv_ui.rs`, `main.rs`):**
   - Hiển thị hộp xác nhận gọn khi vứt đồ Hoàng Kim hoặc trang bị từ 5 dòng ma pháp trở lên, hỗ trợ phím `Enter` (xác nhận) và `Esc` (hủy).

## Hoàn thành khi

- [ ] Giữ chuột trái chạy mượt khi đi ngang qua các cửa sổ thụ động (Chat, F3, F4, F5, F11), không bị dừng đột ngột.
- [ ] Ô nhanh `1–9` hỗ trợ cả click trái nhấc/đặt và kéo thả, hủy bằng chuột phải/`Esc`, hiển thị đúng icon vật phẩm.
- [ ] Tên và thanh máu trên đầu nhân vật chính và người chơi khác được nâng cao hợp lý khi `horse == true`.
- [ ] Thoát game và đăng nhập lại vẫn giữ nguyên chiêu trái/phải, chạy/đi bộ, trạng thái ngựa, chế độ PK và các ô nhanh `1–9`.
- [ ] Vứt đồ Hoàng Kim hoặc đồ `>= 5` dòng hiện hộp xác nhận hỗ trợ `Enter`/`Esc`.
- [ ] `cargo check -p client` và `cargo test -p client` pass.

## Ngoài phạm vi

- Không thay đổi thiết kế, kích thước hay sprite nền của HUD UI hiện tại.
- Không thay đổi lưới hành trang/rương chuẩn gốc (`6×10`).
- Không sửa logic gameplay hay protocol phía `gameserver`/`goddess`.
