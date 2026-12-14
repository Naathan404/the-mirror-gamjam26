<div align="center">

[English](README.md) | **Tiếng Việt**

<img src="Assets/_Game/Art/Icon/LogoGameFinal.png" alt="THE MIRROR — logo dự án với hiệu ứng nhiễu CRT" width="300" />

# THE MIRROR

**KINH DỊ TÂM LÝ · GIẢI ĐỐ · THOÁT KHỎI CĂN PHÒNG**

*Đây là lần đầu bạn tìm cách trốn thoát — hay chỉ là lần duy nhất bạn còn nhớ?*

![Unity](https://img.shields.io/badge/Unity-6000.0.80f1-181717?style=for-the-badge&logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-Gameplay-663399?style=for-the-badge)
![URP](https://img.shields.io/badge/URP-17.0.4-8B1E2D?style=for-the-badge)
![DOTween](https://img.shields.io/badge/DOTween-Animation-B53131?style=for-the-badge)
![Languages](https://img.shields.io/badge/Ng%C3%B4n_ng%E1%BB%AF-VI_%7C_EN-374151?style=for-the-badge)

[Giới thiệu](#giới-thiệu) · [Gameplay](#lối-chơi) · [Tính năng](#tính-năng-nổi-bật) · [Công nghệ](#công-nghệ) · [Cài đặt](#mở-và-chạy-dự-án) · [Nhóm phát triển](#nhóm-phát-triển)

</div>

---

**THE MIRROR** là trò chơi kinh dị giải đố do **MeowgaByte** phát triển. Người chơi phải phân chia sự chú ý giữa những câu đố trên bàn, nguồn pin của đèn và một thực thể đang dần áp sát trong gương. Mỗi quyết định đều ảnh hưởng đến thời gian sống sót và cơ hội thoát thân.

| Thông tin | Chi tiết |
| --- | --- |
| Thể loại | Kinh dị tâm lý, giải đố, thoát khỏi căn phòng |
| Chế độ | Một người chơi |
| Ngôn ngữ | Tiếng Việt, tiếng Anh |
| Engine | Unity 6 |
| Nhóm phát triển | MeowgaByte |

<p align="center">
  <img src="Assets/_Game/Art/ViewArts/BG-5.png" alt="Ảnh bìa: tranh bối cảnh căn phòng trong THE MIRROR" width="100%" />
  <br />
  <sub>Tranh bối cảnh trong dự án THE MIRROR.</sub>
</p>

## Giới thiệu

Người chơi tỉnh dậy trong một căn phòng xa lạ cùng những mảnh ký ức đứt đoạn. Trong gương, một bóng hình âm thầm tiến đến. Gương mặt ấy mang nét quen thuộc, nhưng mọi nỗ lực nhớ lại đều chỉ dẫn đến khoảng trống.

Để thoát thân, người chơi phải giải các câu đố, thu thập mật mã và tìm chìa khóa mở cửa, đồng thời quan sát tấm gương và duy trì nguồn pin cho đèn. Ánh sáng có thể đẩy lùi thực thể, nhưng sau mỗi lần sử dụng, nó lại tiến đến nhanh hơn.

Tưởng chừng cánh cửa đã mở ra lối thoát, người chơi lại tỉnh giấc trong một căn phòng tương tự, với ký ức thêm phần sứt mẻ. Chỉ bóng hình trong gương vẫn chờ đợi.

## Lối chơi

1. **Khám phá căn phòng:** Chuyển giữa ba góc nhìn — gương, bàn giải đố và phía sau.
2. **Giải câu đố:** Hoàn thành các minigame để nhận những mảnh giấy chứa chữ số. Đối chiếu manh mối màu sắc và hình dạng để xác định mã khóa.
3. **Theo dõi thực thể:** Quan sát gương để đánh giá khoảng cách của mối đe dọa. Việc rời mắt khỏi gương khiến thực thể có cơ hội áp sát nhanh hơn.
4. **Sử dụng ánh sáng:** Kích hoạt đèn để đẩy lùi thực thể, sau đó sạc pin để chuẩn bị cho lần tiếp theo. Mỗi lần sử dụng đèn cũng làm thực thể tăng tốc.
5. **Tìm đường thoát:** Hoàn thành đủ bốn minigame, nhập đúng mật mã vào hộp khóa, nhặt chìa và mở cửa.

## Tính năng nổi bật

| Tính năng | Trải nghiệm |
| --- | --- |
| **Câu đố ngẫu nhiên** | Mỗi lượt chọn bốn trong tám minigame, đi kèm mật mã được tạo mới. |
| **Mối đe dọa thích ứng** | Nhịp áp sát của thực thể chịu ảnh hưởng bởi góc nhìn, thời gian rời gương, tiến độ giải đố và các lần mắc lỗi. |
| **Quản lý nguồn sáng** | Đèn đẩy lùi thực thể nhưng làm nó tăng tốc; thời gian sạc tăng sau mỗi lần sử dụng. |
| **Độ khó theo tiến trình** | Cấu hình câu đố thay đổi theo số minigame đã hoàn thành, kết hợp với các mức AI có thể lựa chọn. |
| **Thẩm mỹ CRT/VHS** | Nhiễu hình, ánh đèn chập chờn và âm thanh môi trường tạo không khí bất an. |
| **Bản địa hóa** | Hỗ trợ giao diện và nội dung bằng tiếng Việt, tiếng Anh. |

## Các minigame

| Minigame | Nội dung |
| --- | --- |
| Maze | Tìm đường qua mê cung. |
| Card Match | Ghi nhớ và ghép các cặp thẻ. |
| Wires | Kết nối dây theo quy tắc của câu đố. |
| Word Search | Tìm các từ ẩn trong bảng chữ cái. |
| Lazors | Sắp xếp đường đi của tia laser. |
| Waveform | Điều chỉnh các thành phần sóng để khớp mục tiêu. |
| Mastermind | Suy luận chuỗi ký hiệu từ phản hồi sau mỗi lượt đoán. |
| Switch | Giải câu đố công tắc và các kết nối. |

## Công nghệ

| Công nghệ | Vai trò |
| --- | --- |
| Unity 6 — `6000.0.80f1` | Engine phát triển game. |
| C# | Logic gameplay, hành vi thực thể và hệ thống câu đố. |
| Universal Render Pipeline — `17.0.4` | Render hình ảnh và hiệu ứng đồ họa. |
| DOTween | Animation, chuyển cảnh và hiệu ứng giao diện. |
| Unity Localization — `1.5.12` | Nội dung đa ngôn ngữ. |
| TextMesh Pro / Unity UI | Văn bản và giao diện. |
| Git / Git LFS | Quản lý mã nguồn và tài nguyên nhị phân. |

## Mở và chạy dự án

### Yêu cầu

- Unity Hub và **Unity Editor `6000.0.80f1`**.
- Git và Git LFS để tải đầy đủ hình ảnh, âm thanh và các tài nguyên được lưu bằng LFS.
- Module build tương ứng nếu muốn xuất bản chạy độc lập.

### Các bước

1. Clone repository và tải tài nguyên LFS:

   ```bash
   git lfs install
   git clone https://github.com/Naathan404/the-mirror-gamjam26.git
   cd the-mirror-gamjam26
   git lfs pull
   ```

2. Trong Unity Hub, chọn **Add project from disk** và mở thư mục vừa clone bằng đúng phiên bản Unity.
3. Chờ Unity import tài nguyên và khôi phục các package.
4. Mở `Assets/Scenes/SplashScene.unity`, sau đó nhấn **Play** để chạy từ màn hình khởi động. Có thể mở `Assets/Scenes/_CoreScene.unity` để kiểm tra trực tiếp gameplay.

### Điều khiển cơ bản

| Thao tác | Điều khiển |
| --- | --- |
| Tương tác với đồ vật, nút bấm và giao diện | Chuột trái |
| Chuyển góc nhìn | Các nút điều hướng trên giao diện |
| Xoay số trên hộp khóa | Đặt con trỏ lên vòng số và lăn chuột |
| Dùng đèn / sạc pin | Nút đèn trên giao diện / nút sạc trong phòng |
| Mở hoặc đóng phần cài đặt khi chơi | `Esc` |

### Build

Mở **File → Build Profiles**, chọn nền tảng và kiểm tra danh sách scene theo thứ tự:

1. `Assets/Scenes/SplashScene.unity`
2. `Assets/Scenes/MenuScene.unity`
3. `Assets/Scenes/_CoreScene.unity`

Chọn **Build** hoặc **Build And Run** để xuất game.

## Cấu trúc dự án

```text
Assets/
├── Scenes/                  # Splash, menu và scene gameplay chính
└── _Game/
    ├── Art/                 # Hình ảnh bối cảnh, thực thể và đồ vật
    ├── Data/                # Cấu hình độ khó, âm thanh và ngôn ngữ
    ├── Materials/           # Material của các đối tượng
    ├── Prefabs/             # Minigame, đồ vật và manager
    ├── Scripts/
    │   ├── Core/            # Event bus, bootstrap và hằng số
    │   ├── Camera/          # Chuyển đổi góc nhìn
    │   ├── Entity/          # Hành vi thực thể và jumpscare
    │   ├── LightBulb/       # Đèn, pin và nút sạc
    │   ├── Managers/        # Trạng thái game, UI, âm thanh và scene
    │   ├── Minigames/       # Lớp cơ sở và tám loại minigame
    │   ├── Systems/         # Sinh mật mã, hộp khóa và chìa khóa
    │   ├── Effect/          # Hiệu ứng hình ảnh và âm thanh môi trường
    │   ├── UI/              # Thành phần giao diện
    │   └── Views/           # Hiển thị theo góc nhìn
    ├── Shaders/             # Shader và hiệu ứng CRT
    ├── Sounds/              # Nhạc và hiệu ứng âm thanh
    └── Sprites/             # Sprite cho gameplay và giao diện
```

Các hệ thống chủ yếu trao đổi qua `GameEvents` trong `Assets/_Game/Scripts/Core/GameEvents.cs`. Cấu hình độ khó được tách thành ScriptableObject; `PasscodeController` quản lý mã của từng lượt chơi, còn các minigame kế thừa `MinigameBaseController` để dùng chung vòng đời và cơ chế trao thưởng.

## Nhóm phát triển

<p align="center">
  <img src="Assets/_Game/Art/Icon/MeowgaByte_Logo.png" alt="Logo nhóm MeowgaByte" width="120" />
  <br />
  <strong>MeowgaByte</strong>
  <br />
  Nhóm phát triển THE MIRROR
</p>

- **Repository:** [Naathan404/the-mirror-gamjam26](https://github.com/Naathan404/the-mirror-gamjam26)
- **Báo lỗi và góp ý:** [GitHub Issues](https://github.com/Naathan404/the-mirror-gamjam26/issues)

---

<p align="center"><em>Cánh cửa có thể mở. Vòng lặp thì chưa chắc.</em></p>
